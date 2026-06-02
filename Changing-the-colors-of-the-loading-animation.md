The animated Primo loading file is buried deep in your View Customization package. The file path start in the **assets** folder > **images** folder > **loadingAnimations** folder > **LoadingAnimationJson.json** file.

The animated file format is unusual — a Lottie JSON file. Lottie files are path oriented and stored in JSON-formatted text as opposed to pixels for .jpg images.

I used Github's Copilot AI assistant to edit the text of the JSON file itself — prompting Copilot to "change the animated dots in this Lottie file from shades of purple to shades of red".

However, I've recently found a Lottie editing tool that allows changing of colors without paying in advance— [Lottie Lab](https://www.lottielab.com/). 

In the editing interface, the color selector is at the bottom of the right options panel. You can edit the color by clicking the color swatch or by entering your color hexcodes. Once the colors are set, click the Export button to download your new Lottie file.

***

<img style="width:100%; height:auto; border:1px solid black;" alt="screenshot of Lottie Labs editor" src="https://github.com/user-attachments/assets/e3f3d66a-7018-4225-8953-f7fa80674644" />

[LoadingAnimationJson.json](https://github.com/user-attachments/files/28514497/LoadingAnimationJson.json)

