## File Colocation

So when you create a file in NextJS you have to remember some of the things like

1. The file name must be `page.js` or `page.ts`
2. Use `export default` to your function whenever you create a component.
3. specified server and client component in your files.
4. Don't give an unauthorized name to your file.

## Private Folder

A private folder indicates that it is a private implementation detail and should not be considered by the routing system. The folder and all its subfolders are excluded from routing. To create a private folder, the folder name with an underscore(_)

### Private Folder Example

![image](https://github.com/user-attachments/assets/fda9b13b-e022-49c9-b654-03a513c644ef)

### More On Private Folder

For separating UI logic from routing logic. For consistently organizing internal files across a project. This is for sorting and grouping files in code editors. This is to avoid potential naming conflicts with future NextJS file conventions.

If you want to include and underscore in URL segments, you can prefix the folder name with "%5F", which is the URL-encoded form of an underscore(_).

## Route Groups

Route Groups allows us to logically group our routes and project files without affecting the URL path structure.

![image](https://github.com/user-attachments/assets/34a867a1-e40b-4fda-b2c4-4124f5c80a1a)

## Layouts In NextJS

A page is a UI that is unique to a route. A layout is UI that is shared between multiple pages in the app. You can define a layout by default exporting a React component from a layout.js or layout.tsx. That component should accept a children prop that will be populated with a child page during rendering.

![image](https://github.com/user-attachments/assets/c215a636-9f61-4f49-b5f3-2dc0fe8c1870)

## Nested Layout In NextJS

![image](https://github.com/user-attachments/assets/0c3722b2-6029-4d84-a41c-8bd98df0f82a)

## Route Group Layout

To organize your project in a manner that doesn't affect the URL. To selectively apply a layout to certain segments while leaving others unchanged.

### Route Group Layout Example

![image](https://github.com/user-attachments/assets/67a41de2-962f-44ef-bf73-d6b8679a4379)



