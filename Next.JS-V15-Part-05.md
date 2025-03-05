useparam, usepathname, and usesearchparams Hook params and searchparams In The Server Component

## usePathname

The usePathname hook allows you to retrieve the current path of the URL. Since Server Components don't support hooks, you can't use usePathname. Instead, you might pass the pathname as a prop or handle it at a higher level.  

## useSearchParams

The useSearchParams hook retrieves and manages URL search parameters. Similar to the other hooks, Server Components cannot directly use useSearchParams. Instead, you can use the searchParams object that Next.js provides to Server Components via props. 

![image](https://github.com/user-attachments/assets/bd39f269-db40-4779-a7da-ef55ed07d35a)
