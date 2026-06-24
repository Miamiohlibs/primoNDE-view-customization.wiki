By default, the Primo loading animation is **not** included in the template Customization package. However, we can override the default shades of blue animation by creating a new animation and installing it in the correct location.  

The animated file format is unusual — a Lottie JSON file. Lottie files are path oriented and stored in JSON-formatted text as opposed to pixels for .jpg images. This is a difficult file to edit in code so here are two methods I've used to edit the animations.

## How to change the colors

**Visual editor**: The easiest method is to use an online Lottie editing tool. I've had success with [Lottie Lab](https://www.lottielab.com/). Here is a [copy of the animation already loaded into LottieLab](https://www.lottielab.com/editor?project=3b2c81db-b130-488c-b667-0ba1c41c036d) (Free account required). 

Use the color palate at right to change the colors used in the animation. When complete, click the Export button to get your Lottie file. (screenshot below)

Color-wise, start with your college's darkest primary color (most colleges use two or more shades of the primary color). Then use lighter shades of that base color from there. You can frequently find your official colors by searching your college website for colors or marketing (in Google you can search like this — site:miamioh.edu colors)

**AI method**: I used the Copilot AI assistant built into Visual Studio Code to edit the text of the JSON file itself. I prompted Copilot to "change the animated dots in this Lottie file from shades of purple to shades of red". I then downloaded the edited version.

### Where to install the image 

In your customization package, the resultant animation — which needs to be named **LoadingAnimationJson.json** — will need to be installed in this path — start in the **assets** folder > **images** folder > **loadingAnimations** folder > **LoadingAnimationJson.json** file. The last folder — loadingAnimations — will need to be created for the file.






 

In the editing interface, the color selector is at the bottom of the right options panel. You can edit the color by clicking the color swatch or by entering your color hexcodes. Once the colors are set, click the Export button to download your new Lottie file.

***

<img style="width:100%; height:auto; border:1px solid black;" alt="screenshot of Lottie Labs editor" src="https://github.com/user-attachments/assets/e3f3d66a-7018-4225-8953-f7fa80674644" />

[LoadingAnimationJson.json](https://github.com/user-attachments/files/28514497/LoadingAnimationJson.json)

