# 🚀 WhatsApp Cloud API & Real-Time Webhook Starter (n8n, PHP, AI & CRM)

[![Free Trial](https://shields.io)](https://www.unoffical-api.com)
[![API Docs](https://shields.io)](https://www.unoffical-api.com)
[![Flat Pricing](https://shields.io)](https://www.unoffical-api.com)

Connect **WhatsApp** to **n8n, Dify, ChatGPT, Make, or your own CRM** in under 3 minutes — **no Meta Business Verification delays, no per-message markups**, and **isolated cloud nodes** for every tenant.

👉 **Get Your Free Trial API Token:** [https://www.unoffical-api.com](https://www.unoffical-api.com)  
📖 **Full API & Webhook Documentation:** [https://www.unoffical-api.com](https://www.unoffical-api.com)

---

## 🏗️ Architecture Overview

```text
+------------------+       Instant QR Scan       +------------------------------------+

|  Your WhatsApp   | <-------------------------> |   Isolated Cloud Node (Per Tenant) |
|  Mobile App      |                             |   • Dedicated Linux VM & Static IP |
+------------------+                             |   • Auto Media Decryption -> CDN   |

                                                 |   • Edited Message Decryption      |
                                                 +-----------------+------------------+
                                                                   |
                            +--------------------------------------+--------------------------------------+

                            | (Inbound Real-Time JSON Webhook)                                            | (Outbound REST API)
                            v                                                                             ^
+-------------------------------------------------------+     +-------------------------------------------+-----------+

|  Your Webhook Endpoint (n8n / Dify / PHP / Node.js)   |     |  POST https://www.unoffical-api.com/saas/API/api_v1_send.php          |
|  • 16 Native Event Types (chat, image, video, audio)  |     |         |
|  • Permanent HTTPS Media URLs (file_url)              |     +-------------------------------------------------------+
|  • Ready for AI Agents & MySQL CRM Storage            |
+-------------------------------------------------------+
```

---

## ✨ Why Developers & Agencies Choose This Gateway

- **🔒 True Tenant Isolation:** Every WhatsApp instance runs on its own dedicated cloud node — zero noisy-neighbor bans or shared IP risks.
- **⚡ 16 Real-Time Webhook Events:** Clean, normalized JSON payloads for text, replies, reactions, images, stickers, videos, voice notes (STT-ready), documents, vCards, GPS locations, revokes, read receipts, group updates, and **decrypted edited messages (`isEditedMessage`)**.
- **🖼️ Automatic Media CDN Hosting:** Incoming images, videos, voice notes, and PDFs are automatically decrypted and uploaded to permanent HTTPS CDN links (`file_url`).
- **💰 Predictable Flat Pricing:** Start with a **$0 Free Trial**, then scale with a simple **$25/month flat rate** per instance.
- **🌍 Multi-Language Dashboard & Docs:** Available in English, Traditional Chinese, Simplified Chinese, Japanese, and Spanish.

---

## ⚡ 3-Minute Quick Start

1. **Create a Free Account:** Visit [unoffical-api.com](https://www.unoffical-api.com) and sign in with Google (1-click).
2. **Scan QR Code:** Link your WhatsApp mobile app to provision your isolated cloud node and generate your `API Token`.
3. **Set Your Webhook URL:** Paste your `n8n` Webhook URL or `PHP` endpoint in the dashboard.

---

## 🤖 Connect to n8n / AI Chatbot in 60 Seconds

1. In **n8n**, add a **Webhook** node (`HTTP Method: POST`) and copy the Production URL.
2. Paste that URL into your [Dashboard Webhook Settings](https://www.unoffical-api.com).
3. Filter incoming messages easily using the built-in `chat_type` field (`chat`, `image`, `video`, `audio`, `doc`, `group`, `update`):
   - If `chat_type == "chat"` → Send `msgbody` to **OpenAI / Claude / Dify** node.
   - If `chat_type == "audio"` → Pass `file_url` directly to **OpenAI Whisper** for instant voice-to-text!
4. Reply back to the customer using an **HTTP Request** node (`POST` to your node's `/api/send-message` endpoint).

---

## 💻 Quick Code Examples

### 1. Send a WhatsApp Message (`cURL`)

```bash
$url = "https://www.unoffical-api.com/saas/API/api_v1_send.php";

$payload = [
"api_key"           => "j11_YOUR_ENCRYPTED_TOKEN",
"server_name"       => "AWS-LINUX-001",
"to_phone"          => "441234567890",
"message"           => "Hello! This is an automated notification from the PHP system.",
"api_follow_staff"  => "Sales_Kit_01",
"api_follow_remark" => "PHP API integration test",
"quoted_msg_id"       => "",       // ?? Passed directly
"api_quoted_from_me"  => ""   // ?? Passed directly ('true' or 'false' string)
];

$ch = curl_init($url);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_POST, true);
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($payload));
curl_setopt($ch, CURLOPT_HTTPHEADER, ['Content-Type: application/json']);

$response  = curl_exec($ch);
$http_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);
```

### 2. Receive Real-Time Webhooks (`PHP`)

```php
<?php
header('Content-Type: application/json');
\$payload = json_decode(file_get_contents('php://input'), true);

if (!\$payload) {
    http_response_code(400);
    exit(json_encode(['status' => 'invalid_json']));
}

msgId = payload['MSG_ID'] ?? '';
remoteJid = payload['remoteJid'] ?? '';
sender = payload['SENDER PHONE'] ?? '';
chatType = payload['chat_type'] ?? 'chat'; // chat | image | video | audio | doc | group | update
msgType = payload['msgtype'] ?? '';
text = payload['msgbody'] ?? '';
mediaUrl = payload['file_url'] ?? '';

// Save to MySQL or trigger your AI agent here
file_put_contents('webhook.log', date('c') . " [{\$chatType}/{\(msgType}] {\)sender}: {text mediaUrl}\n", FILE_APPEND);

echo json_encode(['status' => 'ok']);
```

---

## 📦 Sample Webhook JSON Payload

```json
{
  "DIRECTION": "inbound",
  "instanceId": "441234567890",
  "TIME STAMP": 1794676540,
  "SENDER NAME": "Customer Name",
  "SENDER PHONE": "449876543210",
  "whatsapp_avatar": "https://cloudinary.com",
  "API_FOLLOW_STAFF": "Sales_Kit_01",
  "API_FOLLOW_REMARK": "VIP customer follow-up",
  "CHAT_ROOM_ID": "449876543210@s.whatsapp.net",
  "GROUP_TITLE": "N/A (DIRECT CHAT)",
  "remoteJid": "123456781234567@lid",
  "chat_type": "image",
  "msgtype": "imageMessage",
  "mimetype": "image/jpeg",
  "caption": "Is this item still in stock?",
  "fileName": "photo.jpg",
  "msgbody": "Is this item still in stock?",
  "quotedMsgId": "",
  "quotedMsgBody": "",
  "quotedMsgType": "",
  "quotedMsgParticipant": "",
  "file_url": "https://cloudinary.com",
  "degreesLatitude": null,
  "degreesLongitude": null,
  "sequenceNumber": null,
  "message_ststus": "",
  "message_status_update_time": "",
  "MSG_ID": "AC3B42871553B849E5A4FB58E334EAB7"
}
```

---

## 📚 Links & Resources

- **Start Free Trial:** [https://www.unoffical-api.com](https://www.unoffical-api.com)
- **Full API Reference & MySQL Schema:** [https://www.unoffical-api.com/api_docs_en.php](https://www.unoffical-api.com/api_docs_en.php)
