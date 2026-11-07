A button is a clickable, interactive element in a user interface that allows users to perform a specific action, such as submitting a form, confirming a purchase, or closing a modal.

## How to use

In **VolSegStudio**, we use default Mantine's `Button` component, which are usually used in this configuration:

* text - all buttons must display text. To render only icons, use the custom `action-icons` components (internally based on Mantine's `ActionIcon`)
* size - defaults to `sm` in Mantine, though we recommend experimenting with the `compact-` prefix
* radius - defaults to `sm`
* color - automatically inherits the current theme color
* variant:
    * `default` - the standard choice for most actions, tt provides clear visibility without dominating the visual hierarchy
    * `filled` - used to emphasize primary or high-priority actions
    * `outline` - a subtle, less prominent variant that maintains page flow without drawing excessive attention
* title - every button requires a `title` attribute describing its behavior in a third-person sentence, ending with a period (e.g., "Saves the current project.")
* left section icon - whenever logical, include a left-aligned icon to aid UI navigation
* state properties - always utilize properties like `loading` and `disabled` to communicate the application's current state to the user

While this is the standard configuration, properties can be overridden as needed (e.g., applying a smaller size for tight spaces).

## Special custom variants

Beyond this basic configuration, VolSegStudio also implements the following purpose-specific button variants, located in `src/ui/components/common/button`:

* Danger
* Ghost

## Buttons order in dialogues

* `Cancel` & `Delete` - `Cancel` on the left, `Delete` on the right, `Cancel` should be quiet and `Delete` should be loud
