Task 1: Flexbox Property Definitions

display: flex
 Turns an element into a flex container, enabling the use of Flexbox properties to control the layout of its child elements (called flex items).

justify-content: center
 Aligns flex items horizontally along the main axis of the container, centering them within the available space.

flex-direction: row-reverse
 Arranges the flex items from right to left, the reverse of the default row direction.

flex-wrap: wrap
 Allows flex items to wrap onto a new line when there is not enough horizontal space in the container.

align-items: center
 Aligns flex items vertically in the center of the container along the cross axis.

flex-grow
 Defines how much a flex item can expand relative to other items when extra space is available in the flex container.

flex-shrink
 Defines how much a flex item can shrink relative to other items when there is not enough space in the flex container.

align-content
 Controls how multiple lines of flex items are spaced and aligned along the cross axis when the items wrap to new lines.

Task 2: Flexbox Property Matching

justify-content: space-between – Defines how items are aligned along the main axis.

align-items: flex-end – Positions items at the end of the cross axis.

flex-direction: column – Defines whether the flex container arranges its items in a row or a column.

flex-wrap: nowrap – Prevents items from wrapping to a new line, causing them to overflow if necessary.

flex-grow: 1 – Allows items to grow and take up available extra space in the flex container.

Task 3: Reflection Questions

1. What is the primary advantage of using flexbox for layouts compared to traditional methods like floats?
 Flexbox provides a more flexible and efficient way to align, order, and distribute space among elements. It handles both vertical and horizontal alignment easily without requiring complex float or positioning techniques.

2. What does the flex-direction property control in a flex container, and how does it affect item alignment?
 The flex-direction property determines the main axis of the container. It controls whether items are placed in a row or column and affects the direction and flow of the items within the container.

3. What happens when you set flex-wrap to wrap in a flex container with many items?
 When flex-wrap is set to wrap, flex items that cannot fit on one line automatically move to the next line. This helps maintain a responsive and readable layout without squeezing or shrinking the items too much.

