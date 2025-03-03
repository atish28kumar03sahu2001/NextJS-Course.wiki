## Next.JS Installation

CMD Prompt: `npx create-next-app@latest`

## Installation Requirement

What is your project named? my-app

Would you like to use TypeScript? No

Would you like to use ESLint? No

Would you like to use Tailwind CSS? No

Would you like your code inside a `src/` directory? Yes

Would you like to use App Router? (recommended) Yes

Would you like to use Turbopack for `next dev`? Yes

Would you like to customize the import alias (`@/*` by default)? No

What import alias would you like configured? @/*

## Next.JS Component

In Next.js, Client Components and Server Components are part of React's Server Components architecture, allowing you to decide where a component is rendered: on the client (browser) or the server. This architecture helps optimize performance and improve user experience.

## Client Component

Rendered on the client-side (browser). Used when interactivity or client-specific features like event handling are required. Loaded with JavaScript, so they contribute to the bundle size sent to the client. Defined explicitly using the use client directive at the top of the file.

![image](https://github.com/user-attachments/assets/1fc3edc8-3f4a-4080-8c3d-d128aa7f55d7)


## Server Component

Rendered on the server-side and sent as static HTML to the browser. Do not include JavaScript in the client bundle, making them highly performant. By default, all components in the App Router (/app) are Server Components unless explicitly marked as Client Components. Cannot use React hooks like useState or useEffect.

![image](https://github.com/user-attachments/assets/051db75b-c225-4908-8f20-c46ce6d80c3b)



