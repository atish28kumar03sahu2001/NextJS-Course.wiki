## Routing

Next.js automatically maps files inside the pages directory to routes in your application. 

### Example

`pages/index.js → /`

`pages/about.js → /about`

### Routing Image

![image](https://github.com/user-attachments/assets/9f5cae93-0801-4005-8736-bcdae9b7de7f)


## Nested Routes

To create nested routes, you use subdirectories within the pages folder.

### Example

`pages/blog/index.js → /blog`

`pages/blog/post.js → /blog/post`

### Nested Routes Images 1

![image](https://github.com/user-attachments/assets/ca25570a-ac47-44a4-8c47-7807d56b2935)

### Nested Routes Image 2

![image](https://github.com/user-attachments/assets/7c8058e3-5074-4ae9-ab7b-177a443b9514)


## Dynamic Routes

Dynamic routes are created using square brackets ([]) in the file name.

### Example

`pages/blog/[slug].js → /blog/:slug`

Dynamic Routes Image

![image](https://github.com/user-attachments/assets/a29e1798-b7b0-4139-8215-184788417be6)


## Catch All Segments

Catch-all routes are defined using three dots (...) inside square brackets. This is useful for handling routes with varying depths.

### Example

`pages/blog/[...comments].js`

### Catch All Routes Image

![image](https://github.com/user-attachments/assets/efd870ea-0355-4058-b098-88f6771ddf9a)


## Nested Dynamic Routes

You can combine nested routes and dynamic routes

### Nested Dynamic Routes Example

`pages/blog/[slug]/comments/[commentId].js → /blog/:slug/comments/:commentId`

### Nested Dynamic Routes Image

![image](https://github.com/user-attachments/assets/69f703d1-57da-465a-ae9c-7fe15ffb5483)


