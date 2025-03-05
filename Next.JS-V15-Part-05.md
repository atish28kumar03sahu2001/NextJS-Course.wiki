## usePathname

The usePathname hook allows you to retrieve the current path of the URL. Since Server Components don't support hooks, you can't use usePathname. Instead, you might pass the pathname as a prop or handle it at a higher level.  

## useSearchParams

The useSearchParams hook retrieves and manages URL search parameters. Similar to the other hooks, Server Components cannot directly use useSearchParams. Instead, you can use the searchParams object that Next.js provides to Server Components via props. 

![image](https://github.com/user-attachments/assets/bd39f269-db40-4779-a7da-ef55ed07d35a)

## params

In Next.js 14, when you're using Server Components and dynamic routing, the params object is an object that contains the route parameters of the current dynamic segment. It is passed as a prop to the Server Component when the page or layout is rendered.

**Image Params1**

![image](https://github.com/user-attachments/assets/5fe7f56d-4bac-4a69-ae13-e141499fe3b4)

**Image Params2**

![image](https://github.com/user-attachments/assets/02de9f14-ce24-4ef3-adc9-bc10ef755070)

## searchparams

searchParams is an object that contains key-value pairs of the query parameters from the URL. It's similar to req.query in traditional Node.js but is specific to Server Components in Next.js. In Next.js 14, the searchParams object is a new way to handle query parameters in Server Components. It provides access to the query string parameters from the URL, making it easy to work with search-based filters, sorting, and other query-driven features.

![image](https://github.com/user-attachments/assets/e5e68d7b-323f-40be-b151-f22e3818345c)

## Custom 404 & Loading Page

![image](https://github.com/user-attachments/assets/c2f30daf-51f4-4878-a33e-a4b304c8a91e)
