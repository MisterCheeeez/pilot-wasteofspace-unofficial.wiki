Screens!

The first, and most important function is:
**Screen:CreateElement("b", {
c,
c,
c
})**

References
* Screen - Your screen that you got from the port, see the port guide.
* b = The kind of element to create, like Frame, or TextLabel, and so on.
* c = A property, like Size, Text, or BackgroundTransparency.
Example:
`Screen:CreateElement("TextLabel", {

    Text = "Hello World",

    Size = UDim2.fromScale(1, 1),
    Position = UDim2.fromScale(0, 0)

})`