import com.haini.linker.sdk.LinkerClientCrypto;

import com.haini.linker.sdk.LinkerConfig;

import com.haini.linker.sdk.LinkerException;

import com.haini.linker.sdk.LinkerHttpClient;

import com.haini.linker.common.domain.LinkerResponse;

import [com.google](http://com.google).gson.Gson;

import [com.google](http://com.google).gson.JsonObject;

import [com.google](http://com.google).gson.JsonElement;

import java.time.LocalDate;

import java.time.LocalDateTime;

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

    if (state.get("config.createTimeStart") == null) {

        state.put("config.createTimeStart", "");

    }

    if (state.get("config.createTimeEnd") == null) {

        state.put("config.createTimeEnd", "");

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

    String recordedTimeStart = state.getString("config.createTimeStart", "");

    String recordedTimeEnd = state.getString("config.createTimeEnd", "");

    String cursor = state.getString("pagination.cursor", null);

    if (isBlank(cursor)) {

        cursor = null;

    }

    // 核心状态判定：只有在 cursor 存在时才是翻页进行中

    boolean isRunning = (cursor != null);

    String dateMode = state.getString("date.mode", "");

    dateMode = (dateMode != null) ? dateMode.trim().toLowerCase() : "";

    // 获取当前时间戳（精确到秒）

    LocalDateTime currentDateTime = [LocalDateTime.now](http://LocalDateTime.now)();

    DateTimeFormatter dtf = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    String currentDateTimeStr = currentDateTime.format(dtf);

    String currentDateStr = currentDateTimeStr.substring(0, 10);

    String currentYearMonthStr = currentDateTimeStr.substring(0, 7);

    String currentYearStr = currentDateTimeStr.substring(0, 4);

    // 多维度防重检查：兼容 10 位 (yyyy-MM-dd) 和 19 位 (yyyy-MM-dd HH:mm:ss) 完成标记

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

                if (trimmedComplete.length() >= 10) {

                    LocalDate lastDate = LocalDate.parse(trimmedComplete.substring(0, 10));

                    isCompleted = !lastDate.isBefore(LocalDate.parse(currentDateStr));

                }

            }

            if (isCompleted) {

                String modeLabel = isBlank(dateMode) ? "全量" : dateMode;

                [ConnectorLog.info](http://ConnectorLog.info)("【" + dateUnit + "维度|" + modeLabel + "模式】当前周期已完成拉取，完成标记：" 

                        + completeDate + "，跳过本次执行");

                state.put("hasMore", false);

                return ConnectorResult.noData().state(state);

            }

        } catch (Exception e) {

            ConnectorLog.warn("解析上次完成时间失败：" + completeDate + "，将重新开启拉取");

        }

    }

    String actualStartTime = null;

    String actualEndTime = null;

    // ==========================================

    // 4. 确定本次执行的时间参数（格式：yyyy-MM-dd HH:mm:ss）

    // ==========================================

    if (isRunning) {

        // 多批次翻页续拉中，复用已有时间防跨周期漂移

        if ("".equals(dateMode)) {

            actualStartTime = null;

            actualEndTime = null;

        } else {

            actualStartTime = recordedTimeStart.trim();

            actualEndTime = recordedTimeEnd.trim();

            [ConnectorLog.info](http://ConnectorLog.info)("【翻页续拉中】复用已有时间参数（防止跨周期漂移）：" + actualStartTime + " 至 " + actualEndTime);

        }

    } else {

        // 新任务首次启动：按 dateUnit 与 dateMode 策略计算并智能补全时分秒

        LocalDate curDateObj = LocalDate.parse(currentDateStr);

        if ("auto".equals(dateMode)) {

            if ("year".equals(dateUnit)) {

                LocalDate lastYearFirstDay = curDateObj.minusYears(1).withDayOfYear(1);

                LocalDate currentYearEndDay = curDateObj.withDayOfYear(curDateObj.lengthOfYear());

                actualStartTime = lastYearFirstDay.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 00:00:00";

                actualEndTime = currentYearEndDay.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 23:59:59";

            } else if ("month".equals(dateUnit)) {

                LocalDate lastMonthFirstDay = YearMonth.from(curDateObj).minusMonths(1).atDay(1);

                LocalDate currentMonthEndDay = YearMonth.from(curDateObj).atEndOfMonth();

                actualStartTime = lastMonthFirstDay.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 00:00:00";

                actualEndTime = currentMonthEndDay.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 23:59:59";

            } else {

                actualStartTime = curDateObj.minusDays(1).format(DateTimeFormatter.ISO_LOCAL_DATE) + " 00:00:00";

                actualEndTime = currentDateStr + " 23:59:59";

            }

            [ConnectorLog.info](http://ConnectorLog.info)("【Auto模式-新任务|" + dateUnit + "维度】自动计算时间：" + actualStartTime + " 至 " + actualEndTime);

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

                LocalDate s = Year.from(curDateObj).plusYears(offsetStart).atDay(1);

                LocalDate e = Year.from(curDateObj).plusYears(offsetEnd).atMonth(12).atEndOfMonth();

                actualStartTime = s.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 00:00:00";

                actualEndTime = e.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 23:59:59";

            } else if ("month".equals(dateUnit)) {

                LocalDate s = YearMonth.from(curDateObj).plusMonths(offsetStart).atDay(1);

                LocalDate e = YearMonth.from(curDateObj).plusMonths(offsetEnd).atEndOfMonth();

                actualStartTime = s.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 00:00:00";

                actualEndTime = e.format(DateTimeFormatter.ISO_LOCAL_DATE) + " 23:59:59";

            } else {

                actualStartTime = curDateObj.plusDays(offsetStart).format(DateTimeFormatter.ISO_LOCAL_DATE) + " 00:00:00";

                actualEndTime = curDateObj.plusDays(offsetEnd).format(DateTimeFormatter.ISO_LOCAL_DATE) + " 23:59:59";

            }

            [ConnectorLog.info](http://ConnectorLog.info)("【Relative模式-新任务|" + dateUnit + "维度】偏移范围 [" + offsetStart + ", " + offsetEnd + "]，计算时间：" + actualStartTime + " 至 " + actualEndTime);

        } else if ("absolute".equals(dateMode)) {

            String rawStart = state.getString("date.start", "");

            String rawEnd = state.getString("date.end", "");

            if (isBlank(rawStart) || isBlank(rawEnd)) {

                throw new IllegalStateException("【Absolute模式】配置不完整：date.start 或 date.end 不能为空");

            }

            actualStartTime = formatStartTime(rawStart);

            actualEndTime = formatEndTime(rawEnd);

            [ConnectorLog.info](http://ConnectorLog.info)("【Absolute模式-新任务】原始配置 [" + rawStart + ", " + rawEnd + "]，自动补全规范时间：" + actualStartTime + " 至 " + actualEndTime);

        } else {

            actualStartTime = null;

            actualEndTime = null;

            [ConnectorLog.info](http://ConnectorLog.info)("【全量模式】不传递任何时间过滤参数");

        }

        // 仅在新任务启动时记录一次

        state.put("config.createTimeStart", actualStartTime != null ? actualStartTime : "");

        state.put("config.createTimeEnd", actualEndTime != null ? actualEndTime : "");

    }

    // 业务安全提醒：当结束时间晚于今天最后一秒时输出提醒

    String todayEndLimit = currentDateStr + " 23:59:59";

    if (actualEndTime != null && actualEndTime.compareTo(todayEndLimit) > 0) {

        [ConnectorLog.info](http://ConnectorLog.info)("【业务提醒】请求结束时间为当期末 [" + actualEndTime + "]，但实际业务系统当前仅能产生截至今天 [" + currentDateStr + "] 的数据");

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

        // ★ 平级传递：有游标带游标

        if (cursor != null && !cursor.trim().isEmpty()) {

            requestBody.put("cursor", cursor);

        }

        // ★ 平级传递：每一页都完整携带锁定的一致时间范围，保证查询上下文统一

        if (actualStartTime != null && actualEndTime != null) {

            requestBody.put("createTimeStart", actualStartTime);

            requestBody.put("createTimeEnd", actualEndTime);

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

        // 模板 B：多层兼容提取 details 列表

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

    // 6. 维护分页游标与完成状态（格式统一为 yyyy-MM-dd HH:mm:ss）

    // ==========================================

    if (finalHasMore) {

        if (isBlank(finalNextCursor)) {

            throw new IllegalStateException("接口返回 hasMore=true，但未返回有效的 nextCursor");

        }

        state.put("pagination.cursor", finalNextCursor);

    } else {

        state.put("pagination.cursor", "");

        // ★ 记录精确的完成时间戳（yyyy-MM-dd HH:mm:ss）★

        state.put("date.complete", currentDateTimeStr);

        [ConnectorLog.info](http://ConnectorLog.info)("数据全部拉取完成，记录完成时间：" + currentDateTimeStr);

    }

    state.put("hasMore", finalHasMore);

    [ConnectorLog.info](http://ConnectorLog.info)("本次共执行 " + executionCount + " 次请求，累加 details 总条数：" + allDetails.size());

    // 当 hasMore=false 且无 details 数据时返回 noData

    if (!finalHasMore && allDetails.isEmpty()) {

        [ConnectorLog.info](http://ConnectorLog.info)("无数据返回，hasMore=false，details为空");

        return ConnectorResult.noData().state(state);

    }

    // 模板 B：构造 { "code": 200, "data": { "details": [...] } } 返回

    Map<String, Object> finalData = new HashMap<String, Object>();

    finalData.put("details", allDetails);

    Map<String, Object> finalResponse = new HashMap<String, Object>();

    finalResponse.put("code", 200);

    finalResponse.put("data", finalData);

    return ConnectorResult.of(finalResponse).state(state);

}

// 辅助方法：起始时间补全（对齐 00:00:00）

private static String formatStartTime(String input) {

    if (isBlank(input)) return null;

    String s = input.trim();

    if (s.length() == 4) { // yyyy -> yyyy-01-01 00:00:00

        return s + "-01-01 00:00:00";

    } else if (s.length() == 7) { // yyyy-MM -> yyyy-MM-01 00:00:00

        return s + "-01 00:00:00";

    } else if (s.length() == 10) { // yyyy-MM-dd -> yyyy-MM-dd 00:00:00

        return s + " 00:00:00";

    }

    return s;

}

// 辅助方法：结束时间补全（对齐 23:59:59）

private static String formatEndTime(String input) {

    if (isBlank(input)) return null;

    String s = input.trim();

    if (s.length() == 4) { // yyyy -> yyyy-12-31 23:59:59

        return s + "-12-31 23:59:59";

    } else if (s.length() == 7) { // yyyy-MM -> yyyy-MM-末 23:59:59

        try {

            YearMonth ym = YearMonth.parse(s);

            return ym.atEndOfMonth().format(DateTimeFormatter.ISO_LOCAL_DATE) + " 23:59:59";

        } catch (Exception e) {

            return s + "-28 23:59:59";

        }

    } else if (s.length() == 10) { // yyyy-MM-dd -> yyyy-MM-dd 23:59:59

        return s + " 23:59:59";

    }

    return s;

}

// 辅助方法：字符串判空

private static boolean isBlank(String str) {

    return str == null || str.trim().isEmpty();

}

// 辅助方法：对象安全转 int

private static int toInt(Object val, int defaultVal) {

    if (val == null) return defaultVal;

    if (val instanceof Number) return ((Number) val).intValue();

    try {

        return (int) Math.round(Double.parseDouble(String.valueOf(val).trim()));

    } catch (Exception e) {

        return defaultVal;

    }

}

// 网关业务错误解密排查

private static String resolveLinkerBusinessError(LinkerException e, LinkerClientCrypto crypto) {

    String msg = e.getMessage();

    if (msg == null || msg.indexOf('{') < 0) return null;

    try {

        int idx = msg.indexOf('{');

        String jsonFragment = msg.substring(idx);

        Gson gson = new Gson();

        JsonElement elemWrapper = gson.fromJson(jsonFragment, JsonElement.class);

        if (!elemWrapper.isJsonObject()) return null;

        JsonObject wrapper = elemWrapper.getAsJsonObject();

        if (!wrapper.has("encryptedData")) return null;

        String encryptedData = wrapper.get("encryptedData").getAsString();

        String algorithm = wrapper.has("algorithm") ? wrapper.get("algorithm").getAsString() : "SM2";

        LinkerResponse resp = new LinkerResponse();

        resp.setCode(200);

        resp.setMsg("success");

        resp.setEncryptedData(encryptedData);

        resp.setAlgorithm(algorithm);

        String decrypted = crypto.decryptResponse(resp);

        JsonElement elemBiz = gson.fromJson(decrypted, JsonElement.class);

        if (!elemBiz.isJsonObject()) return "decrypted=" + decrypted;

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