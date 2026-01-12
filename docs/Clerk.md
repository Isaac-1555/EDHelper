---
title: React Quickstart
description: Add authentication and user management to your React app with Clerk.
sdk: nextjs, react, js-frontend, chrome-extension, expo, android, ios,
  expressjs, fastify, react-router, remix, tanstack-react-start, go, astro,
  nuxt, vue, ruby, js-backend
sdkScoped: "true"
canonical: /docs/:sdk:/getting-started/quickstart
lastUpdated: 2026-01-07T18:07:12.000Z
availableSdks: nextjs,react,js-frontend,chrome-extension,expo,android,ios,expressjs,fastify,react-router,remix,tanstack-react-start,go,astro,nuxt,vue,ruby,js-backend
notAvailableSdks: ""
activeSdk: react
sourceFile: /docs/getting-started/quickstart.react.mdx
---

<LLMPrompt displayText="Use this pre-built prompt to get started faster." src="_prompts/react-vite-quickstart.md" />

This tutorial will demonstrate how to create a new React app using Vite and add authentication to it using Clerk. If you would like to create an application using the React Router framework, see the <SDKLink href="/docs/react-router/getting-started/quickstart" sdks={["react-router"]}>React Router quickstart</SDKLink>.

<Steps>
  ## Create a React app using Vite

  Run the following commands to create a new React app using [Vite](https://vitejs.dev/guide/#scaffolding-your-first-vite-project):

  ```npm
  npm create vite@latest clerk-react -- --template react-ts
  cd clerk-react
  npm install
  npm run dev
  ```

  ## Install `@clerk/clerk-react`

  The [Clerk React SDK](/docs/reference/react/overview) gives you access to prebuilt components, hooks, and helpers to make user authentication easier.

  Run the following command to install the SDK:

  ```npm
  npm install @clerk/clerk-react
  ```

  ## Set your Clerk API keys

  <SignedIn>
    Add your Clerk <Tooltip><TooltipTrigger>Publishable Key</TooltipTrigger><TooltipContent>Your Clerk **Publishable Key** tells your app what your FAPI URL is, enabling your app to locate and communicate with your dedicated FAPI instance. You can find it on the [**API keys**](https://dashboard.clerk.com/~/api-keys) page in the Clerk Dashboard.</TooltipContent></Tooltip> to your `.env` file.
  </SignedIn>

  <SignedOut>
    1. In the Clerk Dashboard, navigate to the [**API keys**](https://dashboard.clerk.com/~/api-keys) page.
    2. In the **Quick Copy** section, copy your Clerk <Tooltip><TooltipTrigger>Publishable Key</TooltipTrigger><TooltipContent>Your Clerk **Publishable Key** tells your app what your FAPI URL is, enabling your app to locate and communicate with your dedicated FAPI instance. You can find it on the [**API keys**](https://dashboard.clerk.com/~/api-keys) page in the Clerk Dashboard.</TooltipContent></Tooltip>.
    3. Paste your key into your `.env` file.

    The final result should resemble the following:
  </SignedOut>

  ```env {{ filename: '.env' }}
  VITE_CLERK_PUBLISHABLE_KEY={{pub_key}}
  ```

  ## Import the Clerk Publishable Key

  In your `main.tsx` file, import your Clerk <Tooltip><TooltipTrigger>Publishable Key</TooltipTrigger><TooltipContent>Your Clerk **Publishable Key** tells your app what your FAPI URL is, enabling your app to locate and communicate with your dedicated FAPI instance. You can find it on the [**API keys**](https://dashboard.clerk.com/~/api-keys) page in the Clerk Dashboard.</TooltipContent></Tooltip>. You can add an `if` statement to check that it is imported and that it exists. This will prevent running the app without the Publishable Key, and will also prevent TypeScript errors.

  ```tsx {{ filename: 'src/main.tsx', mark: [[6, 7], [9, 11]] }}
  import { StrictMode } from 'react'
  import { createRoot } from 'react-dom/client'
  import './index.css'
  import App from './App.tsx'

  // Import your Publishable Key
  const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY

  if (!PUBLISHABLE_KEY) {
    throw new Error('Add your Clerk Publishable Key to the .env file')
  }

  createRoot(document.getElementById('root')!).render(
    <StrictMode>
      <App />
    </StrictMode>,
  )
  ```

  ## Add `<ClerkProvider>` to your app

  The <SDKLink href="/docs/:sdk:/reference/components/clerk-provider" sdks={["chrome-extension","expo","nextjs","react","react-router","tanstack-react-start"]} code={true}>\<ClerkProvider></SDKLink> component provides session and user context to Clerk's hooks and components. It's recommended to wrap your entire app at the entry point with `<ClerkProvider>` to make authentication globally accessible. See the <SDKLink href="/docs/:sdk:/reference/components/clerk-provider" sdks={["chrome-extension","expo","nextjs","react","react-router","tanstack-react-start"]}>reference docs</SDKLink> for other configuration options.

  Pass your <Tooltip><TooltipTrigger>Publishable Key</TooltipTrigger><TooltipContent>Your Clerk **Publishable Key** tells your app what your FAPI URL is, enabling your app to locate and communicate with your dedicated FAPI instance. You can find it on the [**API keys**](https://dashboard.clerk.com/~/api-keys) page in the Clerk Dashboard.</TooltipContent></Tooltip> as a prop to the component.

  ```tsx {{ filename: 'src/main.tsx', mark: [5, 16, 18] }}
  import { StrictMode } from 'react'
  import { createRoot } from 'react-dom/client'
  import './index.css'
  import App from './App.tsx'
  import { ClerkProvider } from '@clerk/clerk-react'

  // Import your Publishable Key
  const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY

  if (!PUBLISHABLE_KEY) {
    throw new Error('Add your Clerk Publishable Key to the .env file')
  }

  createRoot(document.getElementById('root')!).render(
    <StrictMode>
      <ClerkProvider publishableKey={PUBLISHABLE_KEY}>
        <App />
      </ClerkProvider>
    </StrictMode>,
  )
  ```

  ## Create a header with Clerk components

  You can control which content signed-in and signed-out users can see with the <SDKLink href="/docs/:sdk:/reference/components/overview#control-components" sdks={["react","nextjs","js-frontend","chrome-extension","expo","expressjs","fastify","react-router","remix","tanstack-react-start","go","astro","nuxt","vue","ruby","js-backend"]}>prebuilt control components</SDKLink>. The following example creates a header using the following components:

  * <SDKLink href="/docs/:sdk:/reference/components/control/signed-in" sdks={["astro","chrome-extension","expo","nextjs","nuxt","react","react-router","remix","tanstack-react-start","vue"]} code={true}>\<SignedIn></SDKLink>: Children of this component can only be seen while **signed in**.
  * <SDKLink href="/docs/:sdk:/reference/components/control/signed-out" sdks={["astro","chrome-extension","expo","nextjs","nuxt","react","react-router","remix","tanstack-react-start","vue"]} code={true}>\<SignedOut></SDKLink>: Children of this component can only be seen while **signed out**.
  * <SDKLink href="/docs/:sdk:/reference/components/user/user-button" sdks={["astro","chrome-extension","expo","nextjs","nuxt","react","react-router","remix","tanstack-react-start","vue","js-frontend"]} code={true}>\<UserButton /></SDKLink>: Shows the signed-in user's avatar. Selecting it opens a dropdown menu with account management options.
  * <SDKLink href="/docs/:sdk:/reference/components/unstyled/sign-in-button" sdks={["astro","chrome-extension","expo","nextjs","nuxt","react","react-router","remix","tanstack-react-start","vue"]} code={true}>\<SignInButton /></SDKLink>: An unstyled component that links to the sign-in page. In this example, since no props or [environment variables](/docs/guides/development/clerk-environment-variables) are set for the sign-in URL, this component links to the [Account Portal sign-in page](/docs/guides/account-portal/overview#sign-in).

  ```tsx {{ filename: 'src/App.tsx', mark: [2, [7, 14]] }}
  import './App.css'
  import { SignedIn, SignedOut, SignInButton, UserButton } from '@clerk/clerk-react'

  function App() {
    return (
      <>
        <header>
          <SignedOut>
            <SignInButton />
          </SignedOut>
          <SignedIn>
            <UserButton />
          </SignedIn>
        </header>
      </>
    )
  }

  export default App
  ```

  ## Create your first user

  Run your project with the following command:

  ```npm
  npm run dev
  ```

  Visit your app's homepage at [`http://localhost:5173`](http://localhost:5173). Sign up to create your first user.
</Steps>

## Next step: Add routing with React Router

* <SDKLink href="/docs/guides/development/declarative-mode" sdks={["react-router"]}>Integrate React Router into your Clerk app in declarative mode</SDKLink>

## More resources

Learn more about Clerk components, how to customize them, and how to use Clerk's client-side helpers using the following guides.

<Cards>
  * [Prebuilt components](/docs/reference/components/overview)
  * Learn more about Clerk's suite of components that let you quickly add authentication to your app.

  ***

  * [Customization & localization](/docs/guides/customizing-clerk/appearance-prop/overview)
  * Learn how to customize and localize Clerk components.

  ***

  * [Client-side helpers (hooks)](/docs/reference/hooks/use-user)
  * Learn more about Clerk's client-side helpers and how to use them.
</Cards>
