The loading animation file is buried deep in your View Customization package. Start in the **assets** folder > **images** folder > **loadingAnimations** folder > **LoadingAnimationJson.json** file. 

The file format for the animation is unusual — a Lottie JSON file. Lottie files are created with calculated paths and stored in JSON-formatted text as opposed to pixels for .jpg images. They're similar to .svg files in this manner, but for animation instead of still images.

I initially used Github's AI tool Copilot to edit the text of the JSON file itself — prompting it to "change the animated dots in this Lottie file from shades of purple to shades of red". 

However, I've finally found a Lottie editing tool that allows changing of colors without paying in advance— [Lottie Lab](https://www.lottielab.com/). 

In the editing The colors can be edited in hexcodes with the layer color tool at the bottom right of the screen. I then e

<img style="width:100%; height:auto; border:1px solid black;" alt="screenshot of Lottie Labs editor" src="https://github.com/user-attachments/assets/e3f3d66a-7018-4225-8953-f7fa80674644" />

I tried it today to see if it's something usabled. Using your college's base color (from the college homepage) I've edited the Lottie file and it's attached.

[LoadingAnimationJson.json](https://github.com/user-attachments/files/28514497/LoadingAnimationJson.json)

