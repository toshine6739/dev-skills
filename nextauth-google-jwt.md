# NextAuth Google OAuth with JWT

**Category:** Authentication & User Data

## Problem
Most apps need Google sign-in with access to a stable user identifier (`googleId`) server-side, without the overhead of a database session table.

## Solution
Use NextAuth with the `jwt` strategy and Google provider. Expose `googleId` through the session callback so it's available in API routes via `getServerSession()`.

## Implementation Pattern

**`src/app/api/auth/[...nextauth]/route.ts`**
```ts
import NextAuth from "next-auth";
import GoogleProvider from "next-auth/providers/google";

const handler = NextAuth({
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  session: { strategy: "jwt" },
  callbacks: {
    jwt({ token, account }) {
      if (account?.providerAccountId) {
        token.googleId = account.providerAccountId;
      }
      return token;
    },
    session({ session, token }) {
      if (token.googleId) {
        session.user.googleId = token.googleId as string;
      }
      return session;
    },
  },
});

export { handler as GET, handler as POST };
```

**Type augmentation (`types/next-auth.d.ts`)**
```ts
import "next-auth";
declare module "next-auth" {
  interface Session {
    user: { googleId?: string } & DefaultSession["user"];
  }
}
```

**Using in an API route**
```ts
import { getServerSession } from "next-auth";
import { authOptions } from "@/app/api/auth/[...nextauth]/route";

export async function GET() {
  const session = await getServerSession(authOptions);
  if (!session?.user?.googleId) return new Response("Unauthorized", { status: 401 });
  // use session.user.googleId as stable key
}
```

## Key Rules
- `googleId` is stable across sessions; use it as the Redis/DB key, not `email` (which can change).
- JWT strategy means no database required for sessions — the token lives in a cookie.
- Always guard API routes with `getServerSession()` before accessing user data.

## Applicable When
- Any Next.js app with Google sign-in and no existing user database.

## Relay Translator Reference
- `src/app/api/auth/[...nextauth]/route.ts`
- `src/app/api/user/preferences/route.ts` — uses `session.user.googleId` as Redis key
