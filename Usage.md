## Invocation
This code is usually enough to produce slides:
`\documentclass{beamer}`
`\usetheme{VGTU}`

The theme provides 3 colour variants:
* white (default)
* blue
* gray

You can select any colout theme with
`\usecolortheme[blue]{VGTU}`
`\usecolortheme[gray]{VGTU}`
`\usecolortheme[white]{VGTU}`
`\usecolortheme{VGTU}  % white is the default`

As background image is static one and differs for different languages, the language from the list below should be selected. Lithuanian is the default:
* **en** for English
* **lt** for Lithuanian

For the white background and Lithuanian language use one of:
* \usecolortheme{VGTU}
* \usecolortheme[lt]{VGTU}
* \usecolortheme[white]{VGTU}
* \usecolortheme[lt,white]{VGTU}

For the white background and English language use one of
* \usecolortheme[en]{VGTU}
* \usecolortheme[en,white]{VGTU}

For the blue (my favourite) background and Lithuanian language use one of:
* **\usecolortheme[blue]{VGTU}**
* **\usecolortheme[lt,blue]{VGTU}**

For the blue background and English language use:
* **\usecolortheme[en,blue]{VGTU}**

For the grey background and Lithuanian language use one of:
* **\usecolortheme[grey]{VGTU}**
* **\usecolortheme[lt,grey]{VGTU}**

For the grey background and English language use:
* **\usecolortheme[en,grey]{VGTU}**

##Colours 
The theme defines specific colours, as defined in the Style book:
* VGTUblue as RGB values 0,49,92;
* VGTUgray as RGB values 140,141,143
* VGTUlightGray as RGB values 232,232,232
* VGTUorange as RGB values 247,150,71
* VGTUpaleRed as RGB values 192,80,78
* VGTUolive as RGB values 155,187,88
* VGTUmagenta as RGB values 128,100,161
* VGTUpaleBlue as RGB values 79,129,188

You can use these colour specifications whenever a colour value is required, like 
`\setbeamercolor*{palette sidebar primary}{bg=VGTUblue!10}`

Happy hacking.