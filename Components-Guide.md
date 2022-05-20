# Section
## Usage
The `Section` component is located in `src\Components\Section.jsx` and takes in the following props, all of which are optional:
- `darkTheme`
  - boolean of whether you want a dark background or not
- `alignment`
  - alignment of the elements within the section. Available options: "left", "center", "right"
- `header`
  - string defining the header
- `subheader`
  - string defining the subheader
- `description`
  - string defining the description
- `image`
  - imported image to display in the section
- `alt`
  - description of the image to allow screen readers to read the image
- `url`
  - string of absolute or relative url to page you want button to open on click
- `buttonText`
  - will add a button to the section containing the given string as text inside the button
- `sameTab`
  - boolean for button link to open in same tab or not
- `verticalPadding`
  - number for top and bottom padding of section
## Examples
### Code
```js
import codingImage from "coding.svg";
const whoAmIData = {
    darkTheme: false,
    alignment: "left",
    header: "Who Am I?",
    description:
        "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.",
    image: codingImage,
    alt: "Me at my desk writing some code.",
};

return <Section {...whoAmIData} />;
```
### Desktop
![image](https://user-images.githubusercontent.com/76416063/169423228-a63aea34-e97d-4698-97b1-b4be529c5d1b.png)
### Mobile
![image](https://user-images.githubusercontent.com/76416063/169423377-d4f9e5d0-0dba-493a-952b-60be30eb8b31.png)

# BlogPost
## Usage
The `BlogPost` component is located in `src\Components\BlogPost.jsx` and takes in the following props:
- `title`
  - title as a string
- `description`
  - description as a string
- `image`
  - imported image
- `url`
  - string of relative url to blog post
- `tags`
  - array of strings indicating topics related to the blog post. has no effect on the component, but allows the search tool to more accurately search blogs.

## Examples
### Code
```js
import blog1Image from "pi.jpg";
const blogPostData1 = {
    title: "A bizarre way of evaluating infinite series",
    description:
        "By equating an arbitrary infinite series to a Taylor expansion of some unknown function, can we evaluate the infinite series by finding this unknown function? This is an idea I came up with when studying how Talor expansions work, and this blog post goes into the details of what I uncovered.",
    image: blog1Image,
    url: "blog/1",
    tags: ["math"],
};

return <BlogPost {...blogPostData1} />
```
### Appearance
![image](https://user-images.githubusercontent.com/76416063/169425585-e5b6b696-a0f3-412e-a595-471c28159e1f.png)

