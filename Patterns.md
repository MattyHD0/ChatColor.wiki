# Modes

| Mode                 | Description                                            |
|:---------------------|:-------------------------------------------------------|
| SINGLE               | Use only the first color                               |
| RANDOM               | Use the colors randomly                                |
| LINEAR               | Use all colors in a linear fashion                     |
| LINEAR_IGNORE_SPACES | Use all the colors in a linear way ignoring the spaces |
| GRADIENT             | Makes a gradient with the colors entered               |
| GRADIENT_RANDOM      | Makes a rando mgradient with the colors entered        |

# Examples

All the examples shown here were made with this color setting, just changing the value of `mode`

```yaml
example:
  mode: '...'
  colors:
    - 'RED'
    - 'BLUE'
    - 'GREEN'
```

### SINGLE

This pattern shows only the first color set.

![image](https://user-images.githubusercontent.com/53882787/215634747-94c86490-56f3-4747-8879-ddb6107a6924.png)

### RANDOM

This pattern shows all the colors configured in a random order.

![image](https://user-images.githubusercontent.com/53882787/215635339-2d7f5009-ee16-4bed-90ef-5f7ffd418b5f.png)

### LINEAR

This pattern returns all the configured colors by iterating every 1 letter.

![image](https://user-images.githubusercontent.com/53882787/215634803-0d560456-e859-48db-b72c-e4b18645bff6.png)

### LINEAR_IGNORE_SPACES

This pattern shows all the colors set by iterating every 1 letter but not iterating the spaces.

![image](https://user-images.githubusercontent.com/53882787/215634856-1d3ba1df-0a0c-45af-88b9-01aba8e6071c.png)

### GRADIENT

This pattern shows all the configured colors creating a gradient.

![image](https://user-images.githubusercontent.com/53882787/215635171-dc51e0e1-942b-41bd-b6a1-289c91320a15.png)

### GRADIENT_RANDOM

This pattern displays all the configured colors creating a random order gradient.

![image](https://user-images.githubusercontent.com/53882787/215635272-67f84128-84c4-4cae-afea-653230f8af2d.png)
