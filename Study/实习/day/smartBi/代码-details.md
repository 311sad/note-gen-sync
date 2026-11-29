import com.haini.linker.sdk.LinkerClientCrypto;

import com.haini.linker.sdk.LinkerConfig;

import com.haini.linker.sdk.LinkerException;

import com.haini.linker.sdk.LinkerHttpClient;

import com.haini.linker.common.domain.LinkerResponse;

import [com.google](http://com.google).gson.Gson;

import [com.google](http://com.google).gson.JsonObject;

import [com.google](http://com.google).gson.JsonElement;

import java.time.LocalDate;

import java.time.YearMonth;

import java.time.Year;

import java.time.format.DateTimeFormatter;

import java.util.ArrayList;

import java.util.Arrays;

import java.util.HashMap;

import java.util.List;

import [java.util.Map](http://java.util.Map);

import smartbi.connector.api.ConnectorLog;

import smartbi.connector.api.ConnectorResult;

import smartbi.connector.api.ConnectorState;

@SuppressWarnings("unchecked")

public ConnectorResult run(Map<String, Object> ctx) throws Exception {

    ConnectorState state = ConnectorState.from(ctx);

    // ==========================================

    // 1. 读取并校验基础配置

    // ==========================================

    String gatewayUrl = state.getString("config.gatewayUrl", null);

    String appId = state.getString("config.appId", null);

    String appSecret = state.getString("config.appSecret", null);

    String serverPublicKey = state.getString("config.serverPublicKey", null);

    String clientPrivateKey = state.getString("config.clientPrivateKey", null);

    String apiPath = state.getString("config.apiPath", null);

    int maxExecutions = state.getInt("config.maxExecutions", 0);

    if (isBlank(gatewayUrl) || isBlank(appId)) {

        ConnectorLog.error("配置不完整：gatewayUrl 或 appId 缺失");

        throw new IllegalStateException("配置不完整：gatewayUrl 或 appId 缺失");

    }

    if (isBlank(appSecret) || isBlank(serverPublicKey)) {

        ConnectorLog.error("配置不完整：appSecret 或 serverPublicKey 缺失");

        throw new IllegalStateException("配置不完整：appSecret 或 serverPublicKey 缺失");

    }

    if (isBlank(clientPrivateKey) || isBlank(apiPath)) {

        ConnectorLog.error("配置不完整：clientPrivateKey 或 apiPath 缺失");

        throw new IllegalStateException("配置不完整：clientPrivateKey 或 apiPath 缺失");

    }

    if (maxExecutions <= 0) {

        ConnectorLog.error("配置不完整：maxExecutions 缺失或无效");

        throw new IllegalStateException("配置不完整：maxExecutions 缺失或无效");

    }

    [ConnectorLog.info](http://ConnectorLog.info)("所有关键配置项检查通过");

    // ==========================================

    // 2. 初始化骨架结构（确保 JSON 中展示完整字段）

    // ==========================================

    if (state.get("pagination.cursor") == null) {

        state.put("pagination.cursor", "");

    }

    if (state.get("date.unit") == null) {

        state.put("date.unit", "day"); // 默认日维度

    }

    if (state.get("date.mode") == null) {

        state.put("date.mode", "");

    }

    if (state.get("date.start") == null) {

        state.put("date.start", "");

    }

    if (state.get("date.end") == null) {

        state.put("date.end", "");

    }

    if (state.get("date.range") == null) {

        state.put("date.range", Arrays.asList(-1, 0));

    }

    if (state.get("date.complete") == null) {

        state.put("date.complete", "");

    }

    if (state.get("config.dateStart") == null) {

        state.put("config.dateStart", "");

    }

    if (state.get("config.dateEnd") == null) {

        state.put("config.dateEnd", "");

    }

    // ==========================================

    // 3. 运行状态判定与多周期防重检查

    // ==========================================

    String dateUnit = state.getString("date.unit", "day");

    dateUnit = (dateUnit != null) ? dateUnit.trim().toLowerCase() : "day";

    if (!"month".equals(dateUnit) && !"year".equals(dateUnit)) {

        dateUnit = "day";

    }

    String completeDate = state.getString("date.complete", "");

    String recordedDateStart = state.getString("config.dateStart", "");

    String recordedDateEnd = state.getString("config.dateEnd", "");

    String cursor = state.getString("pagination.cursor", null);

    if (isBlank(cursor)) {

        cursor = null;

    }

    // ★ 核心状态判定：只有在 cursor 存在时才是翻页进行中

    boolean isRunning = (cursor != null);

    String dateMode = state.getString("date.mode", "");

    dateMode = (dateMode != null) ? dateMode.trim().toLowerCase() : "";

    LocalDate currentDate = [LocalDate.now](http://LocalDate.now)();

    String currentDateStr = currentDate.format(DateTimeFormatter.ISO_LOCAL_DATE);

    String currentYearMonthStr = currentDateStr.substring(0, 7); // yyyy-MM

    String currentYearStr = currentDateStr.substring(0, 4);      // yyyy

    // 多维度防重检查：按 天/月/年 判定是否已完成

    if (!isRunning && !isBlank(completeDate)) {

        try {

            boolean isCompleted = false;

            String trimmedComplete = completeDate.trim();

            if ("year".equals(dateUnit)) {

                if (trimmedComplete.length() >= 4) {

                    isCompleted = currentYearStr.equals(trimmedComplete.substring(0, 4));

                }

            } else if ("month".equals(dateUnit)) {

                if (trimmedComplete.length() >= 7) {

                    isCompleted = currentYearMonthStr.equals(trimmedComplete.substring(0, 7));

                }

            } else {

                LocalDate lastDate = LocalDate.parse(trimmedComplete);

                isCompleted = !lastDate.isBefore(currentDate);

            }

            if (isCompleted) {

                String modeLabel = isBlank(dateMode) ? "全量" : dateMode;

                [ConnectorLog.info](http://ConnectorLog.info)("【" + dateUnit + "维度|" + modeLabel + "模式】当前周期已完成拉取，完成标记：" 

                        + completeDate + "，跳过本次执行");

                state.put("hasMore", false);

                return ConnectorResult.noData().state(state);

            }

        } catch (Exception e) {

            ConnectorLog.warn("解析上次完成日期失败：" + completeDate + "，将重新开启拉取");

        }

    }

    String actualDateStart = null;

    String actualDateEnd = null;

    // ==========================================

    // 4. 确定本次执行的日期参数（两层架构 + 自动补全到期末）

    // ==========================================

    if (isRunning) {

        // 多批次翻页续拉中，复用日期防跨周期漂移

        if ("".equals(dateMode)) {

            actualDateStart = null;

            actualDateEnd = null;

        } else {

            actualDateStart = recordedDateStart.trim();

            actualDateEnd = recordedDateEnd.trim();

            [ConnectorLog.info](http://ConnectorLog.info)("【翻页续拉中】复用已有日期参数（防止跨周期漂移）：" + actualDateStart + " 至 " + actualDateEnd);

        }

    } else {

        // 新任务首次启动：按 dateUnit 与 dateMode 策略计算并补全

        if ("auto".equals(dateMode)) {

            if ("year".equals(dateUnit)) {

                LocalDate lastYearFirstDay = currentDate.minusYears(1).withDayOfYear(1);

                LocalDate currentYearEndDay = currentDate.withDayOfYear(currentDate.lengthOfYear());

                actualDateStart = lastYearFirstDay.format(DateTimeFormatter.ISO_LOCAL_DATE);

                actualDateEnd = currentYearEndDay.format(DateTimeFormatter.ISO_LOCAL_DATE);

            } else if ("month".equals(dateUnit)) {

                LocalDate lastMonthFirstDay = YearMonth.from(currentDate).minusMonths(1).atDay(1);

                LocalDate currentMonthEndDay = YearMonth.from(currentDate).atEndOfMonth();

                actualDateStart = lastMonthFirstDay.format(DateTimeFormatter.ISO_LOCAL_DATE);

                actualDateEnd = currentMonthEndDay.format(DateTimeFormatter.ISO_LOCAL_DATE);

            } else {

                actualDateStart = currentDate.minusDays(1).format(DateTimeFormatter.ISO_LOCAL_DATE);

                actualDateEnd = currentDateStr;

            }

            [ConnectorLog.info](http://ConnectorLog.info)("【Auto模式-新任务|" + dateUnit + "维度】自动计算日期：" + actualDateStart + " 至 " + actualDateEnd);

        } else if ("relative".equals(dateMode)) {

            int offsetStart = -1;

            int offsetEnd = 0;

            Object rangeObj = state.get("date.range");

            if (rangeObj instanceof List) {

                List<?> rangeList = (List<?>) rangeObj;

                if (rangeList.size() >= 2) {

                    offsetStart = toInt(rangeList.get(0), -1);

                    offsetEnd = toInt(rangeList.get(1), 0);

                }

            }

            if ("year".equals(dateUnit)) {

                LocalDate s = Year.from(currentDate).plusYears(offsetStart).atDay(1);

                LocalDate e = Year.from(currentDate).plusYears(offsetEnd).atMonth(12).atEndOfMonth();

                actualDateStart = s.format(DateTimeFormatter.ISO_LOCAL_DATE);

                actualDateEnd = e.format(DateTimeFormatter.ISO_LOCAL_DATE);

            } else if ("month".equals(dateUnit)) {

                LocalDate s = YearMonth.from(currentDate).plusMonths(offsetStart).atDay(1);

                LocalDate e = YearMonth.from(currentDate).plusMonths(offsetEnd).atEndOfMonth();

                actualDateStart = s.format(DateTimeFormatter.ISO_LOCAL_DATE);

                actualDateEnd = e.format(DateTimeFormatter.ISO_LOCAL_DATE);

            } else {

                actualDateStart = currentDate.plusDays(offsetStart).format(DateTimeFormatter.ISO_LOCAL_DATE);

                actualDateEnd = currentDate.plusDays(offsetEnd).format(DateTimeFormatter.ISO_LOCAL_DATE);

            }

            [ConnectorLog.info](http://ConnectorLog.info)("【Relative模式-新任务|" + dateUnit + "维度】偏移范围 [" + offsetStart + ", " + offsetEnd + "]，计算日期：" + actualDateStart + " 至 " + actualDateEnd);

        } else if ("absolute".equals(dateMode)) {

            String rawStart = state.getString("date.start", "");

            String rawEnd = state.getString("date.end", "");

            if (isBlank(rawStart) || isBlank(rawEnd)) {

                throw new IllegalStateException("【Absolute模式】配置不完整：date.start 或 date.end 不能为空");

            }

            actualDateStart = formatStartDate(rawStart);

            actualDateEnd = formatEndDate(rawEnd);

            [ConnectorLog.info](http://ConnectorLog.info)("【Absolute模式-新任务】原始配置 [" + rawStart + ", " + rawEnd + "]，自动补全规范日期：" + actualDateStart + " 至 " + actualDateEnd);

        } else {

            actualDateStart = null;

            actualDateEnd = null;

            [ConnectorLog.info](http://ConnectorLog.info)("【全量模式】不传递任何日期过滤参数");

        }

        // 仅在新任务启动时记录一次

        state.put("config.dateStart", actualDateStart != null ? actualDateStart : "");

        state.put("config.dateEnd", actualDateEnd != null ? actualDateEnd : "");

    }

    // 业务安全提醒：当结束日期晚于今天时输出提醒

    if (actualDateEnd != null && actualDateEnd.compareTo(currentDateStr) > 0) {

        [ConnectorLog.info](http://ConnectorLog.info)("【业务提醒】请求结束日期为当期末 [" + actualDateEnd + "]，但实际业务系统当前仅能产生截至今天 [" + currentDateStr + "] 的数据");

    }

    // ==========================================

    // 5. 分页拉取数据并提取 details

    // ==========================================

    LinkerConfig config = LinkerConfig.builder()

            .serverUrl(gatewayUrl)

            .appId(appId)

            .appSecret(appSecret)

            .serverPublicKey(serverPublicKey)

            .clientPrivateKey(clientPrivateKey)

            .sm4Threshold(1024)

            .connectTimeout(30)

            .readTimeout(30)

            .writeTimeout(30)

            .build();

    LinkerHttpClient client = new LinkerHttpClient(config);

    List<Object> allDetails = new ArrayList<Object>();

    boolean finalHasMore = false;

    String finalNextCursor = null;

    int executionCount = 0;

    while (true) {

        executionCount++;

        Map<String, Object> requestBody = new HashMap<String, Object>();

        requestBody.put("pageSize", 20);

        if (cursor != null && !cursor.trim().isEmpty()) {

            requestBody.put("cursor", cursor);

        }

        // 仅当计算出有效日期时传递

        if (actualDateStart != null && actualDateEnd != null) {

            requestBody.put("dateStart", actualDateStart);

            requestBody.put("dateEnd", actualDateEnd);

        }

        Map<String, Object> response;

        try {

            response = (Map<String, Object>) [client.post](http://client.post)(apiPath, requestBody, Map.class);

        } catch (LinkerException e) {

            String realMsg = resolveLinkerBusinessError(e, client.getCrypto());

            if (realMsg != null) {

                throw new IllegalStateException("接口调用失败，网关真实错误: " + realMsg, e);

            }

            throw e;

        }

        if (response == null) {

            throw new IllegalStateException("接口响应为空");

        }

        Object codeValue = response.get("code");

        if (codeValue == null) {

            throw new IllegalStateException("接口响应缺少 code");

        }

        int code;

        try {

            code = codeValue instanceof Number ? ((Number) codeValue).intValue() : Integer.parseInt(String.valueOf(codeValue));

        } catch (NumberFormatException e) {

            throw new IllegalStateException("接口响应中的 code 不是有效数字：" + codeValue, e);

        }

        if (code != 200) {

            throw new IllegalStateException("接口调用失败，code=" + code + ", msg=" + response.get("msg"));

        }

        Object dataValue = response.get("data");

        if (!(dataValue instanceof Map)) {

            throw new IllegalStateException("接口响应缺少 data 对象");

        }

        Map<String, Object> data = (Map<String, Object>) dataValue;

        // ★ 完全按照您提供的逻辑：提取 details 字段（兼容 details 为顶层或在 records 每一项内部的情况） ★

        Object detailsValue = data.get("details");

        if (detailsValue instanceof List) {

            allDetails.addAll((List<Object>) detailsValue);

        } else if (data.get("records") instanceof List) {

            List<Object> records = (List<Object>) data.get("records");

            for (Object item : records) {

                if (item instanceof Map) {

                    Object nestedDetails = ((Map<String, Object>) item).get("details");

                    if (nestedDetails instanceof List) {

                        allDetails.addAll((List<Object>) nestedDetails);

                    } else if (nestedDetails != null) {

                        allDetails.add(nestedDetails);

                    } else {

                        allDetails.add(item);

                    }

                }

            }

        }

        finalHasMore = Boolean.TRUE.equals(data.get("hasMore"));

        Object nextCursorValue = data.get("nextCursor");

        finalNextCursor = nextCursorValue == null ? null : String.valueOf(nextCursorValue).trim();

        cursor = finalNextCursor;

        if (!finalHasMore) {

            break;

        }

        if (maxExecutions > 0 && executionCount >= maxExecutions) {

            break;

        }

    }

    // ==========================================

    // 6. 维护分页游标与完成状态

    // ==========================================

    if (finalHasMore) {

        if (isBlank(finalNextCursor)) {

            throw new IllegalStateException("接口返回 hasMore=true，但未返回有效的 nextCursor");

        }

        state.put("pagination.cursor", finalNextCursor);

    } else {

        state.put("pagination.cursor", "");

        // 彻底完成时盖戳记录完成日期

        state.put("date.complete", currentDateStr);

        [ConnectorLog.info](http://ConnectorLog.info)("数据全部拉取完成，记录完成日期：" + currentDateStr);

    }

    state.put("hasMore", finalHasMore);

    [ConnectorLog.info](http://ConnectorLog.info)("本次共执行 " + executionCount + " 次请求，累加 details 总条数：" + allDetails.size());

    // 当 hasMore=false 且无 details 数据时返回 noData

    if (!finalHasMore && allDetails.isEmpty()) {

        [ConnectorLog.info](http://ConnectorLog.info)("无数据返回，hasMore=false，details为空");

        return ConnectorResult.noData().state(state);

    }

    // ★ 按照您提供的代码规范：构造 { "code": 200, "data": { "details": [...] } } ★

    Map<String, Object> finalData = new HashMap<String, Object>();

    finalData.put("details", allDetails);

    Map<String, Object> finalResponse = new HashMap<String, Object>();

    finalResponse.put("code", 200);

    finalResponse.put("data", finalData);

    return ConnectorResult.of(finalResponse).state(state);

}

// 辅助方法：起始日期智能补全（取期初）

private static String formatStartDate(String input) {

    if (isBlank(input)) {

        return null;

    }

    String s = input.trim();

    if (s.length() == 4) { // yyyy -> yyyy-01-01

        return s + "-01-01";

    } else if (s.length() == 7) { // yyyy-MM -> yyyy-MM-01

        return s + "-01";

    } else if (s.length() >= 10) { // yyyy-MM-dd

        return s.substring(0, 10);

    }

    return s;

}

// 辅助方法：结束日期智能补全（取当期末）

private static String formatEndDate(String input) {

    if (isBlank(input)) {

        return null;

    }

    String s = input.trim();

    if (s.length() == 4) { // yyyy -> yyyy-12-31

        return s + "-12-31";

    } else if (s.length() == 7) { // yyyy-MM -> yyyy-MM-末日

        try {

            YearMonth ym = YearMonth.parse(s);

            return ym.atEndOfMonth().format(DateTimeFormatter.ISO_LOCAL_DATE);

        } catch (Exception e) {

            return s + "-28"; // 容错

        }

    } else if (s.length() >= 10) { // yyyy-MM-dd

        return s.substring(0, 10);

    }

    return s;

}

// 辅助方法：字符串判空

private static boolean isBlank(String str) {

    return str == null || str.trim().isEmpty();

}

// 辅助方法：对象安全转 int

private static int toInt(Object val, int defaultVal) {

    if (val == null) {

        return defaultVal;

    }

    if (val instanceof Number) {

        return ((Number) val).intValue();

    }

    try {

        return (int) Math.round(Double.parseDouble(String.valueOf(val).trim()));

    } catch (Exception e) {

        return defaultVal;

    }

}

// 网关业务错误解密排查

private static String resolveLinkerBusinessError(LinkerException e, LinkerClientCrypto crypto) {

    String msg = e.getMessage();

    if (msg == null || msg.indexOf('{') < 0) {

        return null;

    }

    try {

        int idx = msg.indexOf('{');

        String jsonFragment = msg.substring(idx);

        Gson gson = new Gson();

        JsonElement elemWrapper = gson.fromJson(jsonFragment, JsonElement.class);

        if (!elemWrapper.isJsonObject()) {

            return null;

        }

        JsonObject wrapper = elemWrapper.getAsJsonObject();

        if (!wrapper.has("encryptedData")) {

            return null;

        }

        String encryptedData = wrapper.get("encryptedData").getAsString();

        String algorithm = wrapper.has("algorithm") ? wrapper.get("algorithm").getAsString() : "SM2";

        LinkerResponse resp = new LinkerResponse();

        resp.setCode(200);

        resp.setMsg("success");

        resp.setEncryptedData(encryptedData);

        resp.setAlgorithm(algorithm);

        String decrypted = crypto.decryptResponse(resp);

        JsonElement elemBiz = gson.fromJson(decrypted, JsonElement.class);

        if (!elemBiz.isJsonObject()) {

            return "decrypted=" + decrypted;

        }

        JsonObject biz = elemBiz.getAsJsonObject();

        int bizCode = -1;

        if (biz.has("code") && biz.get("code").isJsonPrimitive()) {

            bizCode = biz.get("code").getAsInt();

        }

        String bizMsg = decrypted;

        if (biz.has("msg") && biz.get("msg").isJsonPrimitive()) {

            bizMsg = biz.get("msg").getAsString();

        }

        return "业务code=" + bizCode + ", msg=" + bizMsg;

    } catch (Exception ex) {

        return null;

    }

}