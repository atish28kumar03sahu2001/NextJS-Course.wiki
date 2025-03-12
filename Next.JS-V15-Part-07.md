## Routing Metadata In NextJS

Ensuring proper search engine optimization (SEO) is crucial for increasing visibility and attracting users. NextJS introduced the Metadata API which allows you to define metadata for each page. Metadata ensures accurate and relevant information is displayed when your pages are shared or indexed.

### Configuring Metadata

1. Export a static metadata object

2. Export a dynamic generateMetadata function

**Metadata rules**

Both layout.tsx and page.tsx files can export metadata. If defined in a layout, it applies to all pages in that layout, but if defined in a page, it applies only to that page.

Metadata is read in order, from the root level down to the final page level, when there's metadata in multiple places for the same route, they get combined, but page metadata will replace layout metadata if they have the same properties.

### Static Metadata Example

![image](https://github.com/user-attachments/assets/c6b1d887-2279-4f83-81e3-3543edfa3660)

### Dynamic Metadata Example

![image](https://github.com/user-attachments/assets/34dfe029-9724-44b9-a516-5a3451079411)
