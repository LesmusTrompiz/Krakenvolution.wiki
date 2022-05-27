# Code standard to use everywhere (including control)
## Casing used for different token types
- **Classes**: PascalCase (first letter of every word uppercase)
- **Methods**: snake_case (underscore '_' between every word)
- **Variables**: depending on the context, the casing changes
    - **Private (inside classes)**: underscore '_' prefix
    - **Constants**: all UPPERCASE

## Comment rules
Comments must be provided for every method and variable (only above their definition). This comments have to use Doxygen syntax. An explanation of the basic working of the code is recommended.
If there is code that's only used for debugging purposes there has to be a comment with the text " -- DEBUG -- " above.

## Folder structures
### High level code
#### ROS structure
### Low level code