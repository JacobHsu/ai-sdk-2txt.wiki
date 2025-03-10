# 2txt 專案技術文檔

## 目錄

1. [專案概述](#專案概述)
2. [技術架構](#技術架構)
3. [專案結構](#專案結構)
4. [關鍵檔案說明](#關鍵檔案說明)
5. [數據流程](#數據流程)
6. [API 調用流程](#api-調用流程)
7. [環境設定](#環境設定)
8. [運行與部署](#運行與部署)
9. [技術亮點](#技術亮點)
10. [常見問題與解決方案](#常見問題與解決方案)

## 專案概述

**2txt** 是一個基於 Next.js 和 Anthropic Claude AI 的圖片轉文字應用程式。它能夠快速分析上傳的圖片，提取圖片中的文字內容，並提供圖片的簡短描述。

### 主要功能

- 支援多種圖片輸入方式：拖放、貼上、點擊上傳
- 支援的圖片格式：JPEG、PNG、GIF 和 WEBP
- 最大檔案大小限制：4.5MB
- 提供兩種輸出：
  - 圖片描述（可用作 alt 文字）
  - 圖片中的文字內容（如果有）
- 提供一鍵複製功能
- 支援暗色模式
- 針對桌面和移動設備優化的界面

## 技術架構

**2txt** 使用以下技術：

- **前端框架**：Next.js 14.2.0
- **樣式設計**：Tailwind CSS
- **AI 整合**：Vercel AI SDK
- **AI 模型**：Anthropic Claude 3 Haiku
- **字體**：Geist Sans 和 Geist Mono
- **通知系統**：Sonner
- **分析工具**：Vercel Analytics

## 專案結構

```
/
├── app/                    # Next.js App Router 結構
│   ├── api/                # API 路由
│   │   └── completion/     # 圖片處理 API
│   │       └── route.ts    # API 處理邏輯
│   ├── globals.css         # 全局 CSS（Tailwind 導入）
│   ├── layout.tsx          # 應用布局
│   ├── page.tsx            # 主頁面
│   └── utils.ts            # 工具函數
├── .env.sample             # 環境變數範例
├── next.config.mjs         # Next.js 配置
├── package.json            # 專案依賴
├── postcss.config.js       # PostCSS 配置
└── tailwind.config.ts      # Tailwind CSS 配置
```

## 關鍵檔案說明

### app/page.tsx

主頁面組件，包含使用者界面和交互邏輯：

- 拖放區域用於接收圖片
- 支援拖放、貼上和點擊上傳
- 使用 `useCompletion` hook 處理 AI 請求
- 顯示處理結果（描述和文字）
- 提供複製功能

關鍵代碼片段：

```typescript
// 初始化 useCompletion hook
const { complete, completion, isLoading } = useCompletion({
  onError: (e) => {
    toast.error(e.message);
    setBlobURL(null);
  },
  onFinish: () => setFinished(true),
});

// 圖片處理和提交函數
async function submit(file?: File | Blob) {
  if (!file) return;
  
  // 驗證圖片格式和大小
  // ...
  
  // 將圖片轉換為 base64 格式
  const base64 = await toBase64(file);
  
  // 創建圖片的 blob URL 用於顯示
  setBlobURL(URL.createObjectURL(file));
  setFinished(false);
  
  // 調用 complete 函數發送 base64 圖片到 API
  complete(base64);
}
```

### app/api/completion/route.ts

API 路由處理邏輯：

- 接收 base64 編碼的圖片
- 驗證圖片大小和格式
- 使用 Anthropic 的 Claude 3 Haiku 模型處理圖片
- 要求模型返回圖片描述和文字內容，用三角符號 (▲) 分隔
- 以流的形式返回結果

關鍵代碼片段：

```typescript
export async function POST(req: Request) {
  const { prompt } = await req.json();
  
  // 驗證圖片大小和格式
  // ...
  
  // 解碼 base64 圖片
  const { mimeType, image } = decodeBase64Image(prompt);
  
  // 調用 AI 模型
  const result = await streamText({
    messages: [
      {
        role: "user",
        content: [
          {
            type: "text",
            text: "Begin each of the following with a triangle symbol (▲ U+25B2): First, a brief description of the image to be used as alt text. Do not describe or extract text in the description. Second, the text extracted from the image, with newlines where applicable. Un-obstruct text if it is covered by something, to make it readable. If there is no text in the image, only respond with the description. Do not include any other information. Example: ▲ Lines of code in a text editor.▲ const x = 5; const y = 10; const z = x + y; console.log(z);",
          },
          {
            type: "image",
            image,
            mimeType,
          },
        ],
      },
      {
        role: "assistant",
        content: [
          {
            type: "text",
            text: "▲",
          },
        ],
      },
    ],
    model: anthropic("claude-3-haiku-20240307"),
    maxTokens: 300,
  });
  
  // 返回流式響應
  return new StreamingTextResponse(result.toAIStream());
}
```

### app/layout.tsx

應用布局：

- 設定頁面標題和描述
- 導入 Geist 字體
- 定義頁面結構（標題、主內容、頁腳）
- 集成 Sonner 提供 toast 通知
- 集成 Vercel Analytics

### app/utils.ts

工具函數：

- 定義支援的圖片類型
- 提供驗證圖片類型的函數

```typescript
type SupportedImageTypes =
  | "image/jpeg"
  | "image/png"
  | "image/gif"
  | "image/webp";

export function isSupportedImageType(
  type: string
): type is SupportedImageTypes {
  return ["image/jpeg", "image/png", "image/gif", "image/webp"].includes(
    type
  );
}
```

## 數據流程

整個應用的數據流程如下：

1. 用戶通過拖放、貼上或上傳提供圖片
2. 前端驗證圖片格式和大小
3. 圖片轉換為 base64 格式
4. base64 圖片發送到後端 API
5. 後端再次驗證圖片
6. 後端使用 Claude AI 模型處理圖片
7. AI 模型返回圖片描述和文字內容
8. 結果以流的形式返回給前端
9. 前端將結果分割為描述和文字內容
10. 結果顯示在頁面上，用戶可以複製

## API 調用流程

### 前端調用過程 (app/page.tsx)

1. **初始化 useCompletion hook**:

   ```typescript
   const { complete, completion, isLoading } = useCompletion({
     onError: (e) => {
       toast.error(e.message);
       setBlobURL(null);
     },
     onFinish: () => setFinished(true),
   });
   ```
   
   這個 hook 來自 Vercel 的 AI SDK (`ai/react`)，它提供了與 AI 完成 API 交互的功能。 `import { useCompletion } from "ai/react";`

2. **圖片處理和提交**:
   當用戶通過拖放、貼上或上傳提供圖片時，會調用 \app\page.tsx `submit` 函數：
   ```typescript
   async function submit(file?: File | Blob) {
     if (!file) return;

     // 驗證圖片格式
     if (!isSupportedImageType(file.type)) {
       return toast.error(
         "Unsupported format. Only JPEG, PNG, GIF, and WEBP files are supported."
       );
     }

     // 驗證圖片大小
     if (file.size > 4.5 * 1024 * 1024) {
       return toast.error("Image too large, maximum file size is 4.5MB.");
     }

     // 將圖片轉換為 base64 格式
     const base64 = await toBase64(file);

     // 再次驗證 base64 大小
     if (base64.length > 6_464_471) {
       return toast.error("Image too large, maximum file size is 4.5MB.");
     }

     // 創建圖片的 blob URL 用於顯示
     setBlobURL(URL.createObjectURL(file));
     setFinished(false);
     
     // 調用 complete 函數發送 base64 圖片到 API
     complete(base64);
   }
   ```

3. **toBase64 函數**:
   將圖片檔案轉換為 base64 格式：
   ```typescript
   function toBase64(file: File | Blob): Promise<string> {
     return new Promise((resolve, reject) => {
       const reader = new FileReader();
       reader.readAsDataURL(file);
       reader.onload = () => {
         if (typeof reader.result !== "string") return;
         resolve(reader.result);
       };
       reader.onerror = (error) => reject(error);
     });
   }
   ```

### useCompletion hook 的內部工作原理

`useCompletion` hook 在內部會：

1. 當 `complete` 函數被調用時，它會向 `/api/completion` 端點發送 POST 請求
2. 請求的 body 包含 `prompt` 字段，值為 base64 編碼的圖片
3. 它會自動處理流式響應，並將結果更新到 `completion` 狀態變數中

### 後端處理 (app/api/completion/route.ts)

1. **接收請求**:
   ```typescript
   export async function POST(req: Request) {
     const { prompt } = await req.json();
     // ...
   }
   ```
   
   API 路由接收 POST 請求，從請求體中提取 `prompt` (base64 編碼的圖片)。

2. **驗證和處理圖片**:
   ```typescript
   // 驗證圖片大小
   if (prompt.length > 6_464_471) {
     return new Response("Image too large, maximum file size is 4.5MB.", {
       status: 400,
     });
   }

   // 解碼 base64 圖片
   const { mimeType, image } = decodeBase64Image(prompt);

   // 驗證圖片格式
   if (!mimeType || !image)
     return new Response("Invalid image data", { status: 400 });

   if (!isSupportedImageType(mimeType)) {
     return new Response(
       "Unsupported format. Only JPEG, PNG, GIF, and WEBP files are supported.",
       { status: 400 }
     );
   }
   ```

3. **調用 AI 模型**:
   ```typescript
   const result = await streamText({
     messages: [
       {
         role: "user",
         content: [
           {
             type: "text",
             text: "Begin each of the following with a triangle symbol (▲ U+25B2): First, a brief description of the image to be used as alt text. Do not describe or extract text in the description. Second, the text extracted from the image, with newlines where applicable. Un-obstruct text if it is covered by something, to make it readable. If there is no text in the image, only respond with the description. Do not include any other information. Example: ▲ Lines of code in a text editor.▲ const x = 5; const y = 10; const z = x + y; console.log(z);",
           },
           {
             type: "image",
             image,
             mimeType,
           },
         ],
       },
       {
         role: "assistant",
         content: [
           {
             type: "text",
             text: "▲",
           },
         ],
       },
     ],
     model: anthropic("claude-3-haiku-20240307"),
     maxTokens: 300,
   });
   ```
   
   使用 Anthropic 的 Claude 3 Haiku 模型處理圖片，要求模型返回圖片描述和文字內容。

4. **返回流式響應**:
   ```typescript
   return new StreamingTextResponse(result.toAIStream());
   ```
   
   使用 `StreamingTextResponse` 將 AI 模型的響應以流的形式返回給前端。

在前端，useCompletion hook 接收流式響應並將結果存儲在 completion 狀態變數中。

然後由於 Claude 的回應格式是 ▲描述▲文字，前端使用 split 方法將結果分割為描述和文字內容：
pags.tsx `const [description, text] = completion.split("▲");`  

## 環境設定

專案需要一個 Anthropic API 金鑰才能運行。設定步驟：

1. 在 [Anthropic Console](https://console.anthropic.com/) 註冊並獲取 API 金鑰
2. 創建 `.env.local` 檔案並設定：
   ```
   ANTHROPIC_API_KEY=your-api-key
   ```

## 運行與部署

### 本地運行

1. 安裝依賴：
   ```
   pnpm install
   ```

2. 啟動開發伺服器：
   ```
   pnpm dev
   ```

3. 訪問 http://localhost:3000 查看應用

### 部署

專案可以輕鬆部署到 Vercel：

- 使用頁腳中的 "deploy" 連結
- 或者將專案推送到 GitHub 並在 Vercel 中導入
- 確保在 Vercel 項目設定中添加 `ANTHROPIC_API_KEY` 環境變數

## 技術亮點

1. **Vercel AI SDK**：使用 `useCompletion` hook 和 `streamText` 函數處理 AI 請求
2. **Streaming 響應**：使用 `StreamingTextResponse` 實現流式返回結果，提供更好的用戶體驗
3. **Tailwind CSS**：使用 Tailwind 進行響應式設計
4. **Geist 字體**：使用 Vercel 的 Geist 字體系統
5. **暗色模式支援**：自動適應系統主題
6. **移動端優化**：針對觸控設備提供不同的上傳界面
7. **多種輸入方式**：支援拖放、貼上和點擊上傳

## 常見問題與解決方案

### 1. postcss.config.js 格式問題

在 Windows 環境中，如果遇到以下錯誤：

```
Error: Failed to load external module C:\github\vercel\ai-sdk-2txt/./postcss.config.js: Error [ERR_UNSUPPORTED_ESM_URL_SCHEME]: Only URLs with a scheme in: file, data, and node are supported by the default ESM loader. On Windows, absolute paths must be valid file:// URLs. Received protocol 'c:'
```

解決方案是將 postcss.config.js 從 CommonJS 格式改為 ESM 格式：

```javascript
// 修改前 (CommonJS)
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};

// 修改後 (ESM)
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

### 2. 圖片大小限制

如果上傳的圖片超過 4.5MB，會顯示錯誤訊息。這是因為 Claude API 有圖片大小限制。

解決方案：
- 壓縮圖片
- 裁剪圖片
- 使用較低解析度的圖片

### 3. 不支援的圖片格式

如果上傳的圖片格式不是 JPEG、PNG、GIF 或 WEBP，會顯示錯誤訊息。

解決方案：
- 將圖片轉換為支援的格式
- 使用線上工具或桌面應用程式進行轉換



