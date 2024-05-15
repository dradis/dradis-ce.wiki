We try to at least meet Level A of the [WCAG 2.0 Guidelines](https://www.w3.org/TR/WCAG20/#guidelines) and [Section 508 standards](https://www.access-board.gov/guidelines-and-standards/communications-and-it/about-the-section-508-standards/guide-to-the-section-508-standards/web-based-intranet-and-internet-information-and-applications-1194-22).

While developing Dradis features, ensure that:
* All input elements must have a single `<label>` element.
  * Add 'visually-hidden' class where necessary if we don't want the label visible in the UI.
* All images that are a link need alt text
* All aria-labelledby attributes must be associated with a DOM ID containing text.
* All text elements must have a minimum 4.5:1 contrast ratio (WCAG Level A).

To aid in finding accessibility errors like the above, use the [WAVE browser extension](https://wave.webaim.org/extension/).
Once you have WAVE installed, navigate to the view you would like to evaluate for accessibility issues and activate the WAVE extension.

[WAVE Usage guide (video)](https://youtu.be/ITUDiTgAZY0)

Meeting and/or exceeding guidelines
-

To adjust fonts or element colors to meet the WCAG standards, you can use the WAVE tool's "Contrast" tab:

<img width="367" alt="WAVE contrast tab" src="https://user-images.githubusercontent.com/46340573/222458002-6edc6731-af86-49ed-ac17-94f79c92e7b6.png">

ㅤ

Take note of the original Hex values:

<img width="380" alt="Hex values before any adjustments" src="https://user-images.githubusercontent.com/46340573/222458229-ee785ffb-5b75-437c-8c8b-dd7754db9931.png">

ㅤ

Adjust the foreground and/or background lightness sliders to get a contrast ratio of at least 4.5:1. Note: adjusting the hex values manually without using the sliders can be handy also if the lightness adjustment changes the color too drastically (use your judgment).

<img width="380" alt="Adjustment sliders" src="https://user-images.githubusercontent.com/46340573/222458361-2306afc0-bebc-46e1-a651-618645c14793.png">

ㅤ

You will see the Normal Text and Large Text pass AA level standards:

<img width="379" alt="Contrast ratio meets AA standards" src="https://user-images.githubusercontent.com/46340573/222458457-c072a64c-992a-4768-a41a-113021c5a4e1.png">

ㅤ

Take these new Hex color values:

<img width="381" alt="New Hex value " src="https://user-images.githubusercontent.com/46340573/222458544-fa6cdffe-67b7-470c-9524-3ca1c82bd034.png">

ㅤ

Now you will have to adjust the CSS using these new hex values. 
* If you need to do an app-wide adjustment of a color, you can adjust the color directly in the variables.scss file. Replace the variable's old hex value with this new hex value.
* If you need to do an adjustment in isolation (not a global adjustment using the variables.scss file), find the stylesheet that defines the color of the element. It will be using a scss variable which will need to be lightened or darkened by a certain percentage value. Use [Sass Color Calculator](https://sasscolorcalculator.com/) to get the percentage difference between the current value of the sass variable and the hex code from above.

![Percentage difference calcuated by SASS Color Calculator](https://user-images.githubusercontent.com/46340573/222458700-90da6f79-8e79-4135-8575-69124973bbfb.png)

In this case, we would change the color property of the element from 
```css
color: $variableName; 
```
to 
```css
color: darken($variableName, 1.18); 
```
**Note:** Rounding up to the nearest 10th or 100th is fine but if you are rounding down ensure the color passes the WAVE contrast check (adjust accordingly).
