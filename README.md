# Dark-Chat
dark-chat/
├── App.tsx
├── src/
│   ├── auth/
│   │   ├── authService.ts
│   │   └── tokenStore.ts
│   ├── crypto/
│   │   ├── e2ee.ts
│   │   └── types.ts
│   ├── screens/
│   │   └── SignInScreen.tsx
│   └── config.ts
└── .env.example
npx create-expo-app@latest dark-chat --template blank-typescript
cd dark-chat
npx expo install expo-secure-store
export const API_URL = process.env.EXPO_PUBLIC_API_URL;

if (!API_URL) {
  throw new Error("EXPO_PUBLIC_API_URL is not configured");
}
