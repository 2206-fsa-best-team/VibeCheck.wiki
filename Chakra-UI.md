# Making a visually appealing site
Given that our app would be used both by mobile and desktop users, we wanted a user experience that would shine in any situation.

We decided to use [Chakra UI](https://chakra-ui.com/) to accomplish this

## A component based front-end framework
Chakra UI is component-based, that means that, unlike something like Tailwind CSS, Chakra has pre-built react components that utilize style props to control CSS styling. 

This allowed us to have consistent styling throughout the app, while writing code in easy to read syntax we were already familiar with.
Like this:
``` js
<Box
      bg={useColorModeValue("gray.300", "#0a0f1c")}
      px={4}
      py={2}
      pb={5}
      pos={"fixed"}
      bottom={0}
      w={"100%"}
      zIndex={999}
    >
      <Flex align={"space-between"} h={10}>
        <Spacer />
        <Link to="/moments">
          <Icon
            variant="ghost"
            color={"tomato"}
            aria-label="All Moments Page"
            w={10}
            h={10}
            as={MdFormatListBulleted}
          />
``` 

## Responsive design
Chakra UI also allows for easy implementation of responsive design via "breakpoints" which are different display widths at which point you can set your components to behave differently. For example we used those breakpoint to display a different navigation interface to users on desktop as compared to those on mobile. 

Desktop:

![image](https://user-images.githubusercontent.com/105730827/187775877-7d811086-efc2-4741-9f80-6945ff0affec.png)


Mobile:

<img width="377" alt="image" src="https://user-images.githubusercontent.com/105730827/187776046-067c9a35-180d-48c5-9075-c24c7ca3e031.png">


## Light/Dark mode
Chakra UI also comes with some great React Hooks to allow for use of a color mode.

``` js
import { useColorMode } from "@chakra-ui/react"
const { colorMode, toggleColorMode } = useColorMode();
//example component
<Button bg={useColorModeValue('red", "pink") />
```

by incorporating these hooks in our components we were able to design the whole site with light and dark mode views, just tap the sun or moon icon at any time. 

![image](https://user-images.githubusercontent.com/105730827/187778079-fa39cf6d-2a88-4797-afe0-feb7aedc499d.png)