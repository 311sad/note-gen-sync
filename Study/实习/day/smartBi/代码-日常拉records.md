import com.haini.linker.sdk.LinkerClientCrypto;

import com.haini.linker.sdk.LinkerConfig;

import com.haini.linker.sdk.LinkerException;

import com.haini.linker.sdk.LinkerHttpClient;

import com.haini.linker.common.domain.LinkerResponse;

import [com.google](http://com.google).gson.Gson;

import [com.google](http://com.google).gson.JsonObject;

import [com.google](http://com.google).gson.JsonElement;

import java.time.LocalDate;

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

    // 3. 运行状态判定与全模式每日防重检查

    // ==========================================

    String completeDate = state.getString("date.complete", "");

    String recordedDateStart = state.getString("config.dateStart", "");

    String recordedDateEnd = state.getString("config.dateEnd", "");

    // 读取分页游标并进行严格空值转换

    String cursor = state.getString("pagination.cursor", null);

    if (isBlank(cursor)) {

        cursor = null;

    }

    // ★ 核心状态判定：只有在 cursor 存在时才是翻页进行中，若不存在则一律视为刚开始

    boolean isRunning = (cursor != null);

    String dateMode = state.getString("date.mode", "");

    dateMode = (dateMode != null) ? dateMode.trim().toLowerCase() : "";

    LocalDate currentDate = [LocalDate.now](http://LocalDate.now)();

    String currentDateStr = currentDate.format(DateTimeFormatter.ISO_LOCAL_DATE);

    // 【全模式每日只拉取一次防重检查】：只有在非运行中（刚开始）且今天已完成过时，才跳过

    if (!isRunning && !isBlank(completeDate)) {

        try {

            LocalDate lastDate = LocalDate.parse(completeDate.trim());

            if (!lastDate.isBefore(currentDate)) {

                String modeLabel = isBlank(dateMode) ? "全量" : dateMode;

                [ConnectorLog.info](http://ConnectorLog.info)("【" + modeLabel + "模式】今日已完成拉取，完成日期：" + completeDate + "，跳过本次执行");

                state.put("hasMore", false);

                return ConnectorResult.noData().state(state);

            }

        } catch (Exception e) {

            ConnectorLog.warn("解析上次完成日期失败：" + completeDate + "，将重新拉取");

        }

    }

    String actualDateStart = null;

    String actualDateEnd = null;

    if ("".equals(dateMode)) {

        // 全量模式：不传递日期参数

        actualDateStart = null;

        actualDateEnd = null;

        state.put("config.dateStart", "");

        state.put("config.dateEnd", "");

        [ConnectorLog.info](http://ConnectorLog.info)("【全量模式】不传递任何日期过滤参数");

    } else if (isRunning && !isBlank(recordedDateStart) && !isBlank(recordedDateEnd)) {

        // ★ 核心防跨天机制 ★：翻页续拉中（cursor!=null），直接锁定并复用已有日期，杜绝跨天漂移

        actualDateStart = recordedDateStart.trim();

        actualDateEnd = recordedDateEnd.trim();

        [ConnectorLog.info](http://ConnectorLog.info)("【翻页续拉中】复用已有日期参数（防止跨天漂移）：" + actualDateStart + " 至 " + actualDateEnd);

    } else {

        // 开启新任务（包含：跨天新调度、首次运行、或人工清空 date.complete 重新拉取）

        if ("auto".equals(dateMode)) {

            actualDateStart = currentDate.minusDays(1).format(DateTimeFormatter.ISO_LOCAL_DATE);

            actualDateEnd = currentDateStr;

            [ConnectorLog.info](http://ConnectorLog.info)("【Auto模式-新任务】自动计算日期：" + actualDateStart + " 至 " + actualDateEnd);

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

            actualDateStart = currentDate.plusDays(offsetStart).format(DateTimeFormatter.ISO_LOCAL_DATE);

            actualDateEnd = currentDate.plusDays(offsetEnd).format(DateTimeFormatter.ISO_LOCAL_DATE);

            [ConnectorLog.info](http://ConnectorLog.info)("【Relative模式-新任务】偏移天数 [" + offsetStart + ", " + offsetEnd + "]，计算日期：" + actualDateStart + " 至 " + actualDateEnd);

        } else if ("absolute".equals(dateMode)) {

            String start = state.getString("date.start", "");

            String end = state.getString("date.end", "");

            if (isBlank(start) || isBlank(end)) {

                throw new IllegalStateException("【Absolute模式】配置不完整：date.start 或 date.end 不能为空");

            }

            actualDateStart = start.trim();

            actualDateEnd = end.trim();

            [ConnectorLog.info](http://ConnectorLog.info)("【Absolute模式-新任务】指定日期范围：" + actualDateStart + " 至 " + actualDateEnd);

        }

        // 写入 config 供后续翻页批次锁定复用（此处不触碰 date.complete）

        state.put("config.dateStart", actualDateStart != null ? actualDateStart : "");

        state.put("config.dateEnd", actualDateEnd != null ? actualDateEnd : "");

    }

    // ==========================================

    // 4. 分页拉取数据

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

    List<Object> allRecords = new ArrayList<Object>();

    Map<String, Object> lastResponse = null;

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

        Object recordsValue = data.get("records");

        if (!(recordsValue instanceof List)) {

            throw new IllegalStateException("接口响应中的 data.records 不是数组");

        }

        List<Object> records = (List<Object>) recordsValue;

        allRecords.addAll(records);

        lastResponse = response;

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

    // 5. 维护分页游标与完成状态

    // ==========================================

    if (finalHasMore) {

        if (isBlank(finalNextCursor)) {

            throw new IllegalStateException("接口返回 hasMore=true，但未返回有效的 nextCursor");

        }

        state.put("pagination.cursor", finalNextCursor);

        // 拉取未完全结束，不碰 date.complete，保留历史完成状态

    } else {

        // 数据已全部拉完，清空分页游标

        state.put("pagination.cursor", "");

        // ★ 全生命周期唯一的写入点：只有彻底完成时，才盖戳更新为当天日期！

        state.put("date.complete", currentDateStr);

        [ConnectorLog.info](http://ConnectorLog.info)("数据全部拉取完成，记录完成日期：" + currentDateStr);

    }

    state.put("hasMore", finalHasMore);

    [ConnectorLog.info](http://ConnectorLog.info)("本次共执行 " + executionCount + " 次请求，累加 records 总条数：" + allRecords.size());

    // 当 hasMore=false 且无数据时返回 noData

    if (!finalHasMore && allRecords.isEmpty()) {

        [ConnectorLog.info](http://ConnectorLog.info)("无数据返回，hasMore=false，records为空，直接返回 noData");

        return ConnectorResult.noData().state(state);

    }

    // 组装累计 records 返回

    if (lastResponse != null && lastResponse.get("data") instanceof Map) {

        Map<String, Object> data = (Map<String, Object>) lastResponse.get("data");

        data.put("records", allRecords);

    }

    return ConnectorResult.of(lastResponse).state(state);

}

// 辅助方法：字符串判空

private static boolean isBlank(String str) {

    return str == null || str.trim().isEmpty();

}

// 辅助方法：对象安全转 int（支持浮点型数字字符串如 "-1.0"）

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