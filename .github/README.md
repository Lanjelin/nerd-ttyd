# ttyd - Share your terminal over the web

ttyd is a simple command-line tool for sharing terminal over the web.  
This repo offers an automatic build on latest version that includes `JetBrains NerdFont`, and the Chinese font `Sarasa Mono SC`.  

## [ttyd-ng](https://github.com/lanjelin/ttyd-ng)
As the latest release of the upstream [ttyd](https://github.com/tsl0922/ttyd) is [over 2 years old](https://github.com/tsl0922/ttyd/releases/tag/1.7.7), and its list of issues/PR only grows, I've made a fork where I've added the most important fixes, updated dependencies, and added new features like [custom font loading](https://github.com/lanjelin/ttyd-ng#custom-terminal-font) (locally or from CDN), as well as a [PWA mode](https://github.com/lanjelin/ttyd-ng#mobile-installed-app) with a proper softkeys overlay.

## Installation

Download the [latest version](https://github.com/Lanjelin/nerd-ttyd/releases/latest) of the patched binary from releases, and make it executable.

`wget -q -O /usr/sbin/ttyd.nerd https://github.com/Lanjelin/nerd-ttyd/releases/download/1.7.7/ttyd.x86_64 && chmod +x /usr/sbin/ttyd.nerd`

Run the modified binary with the following flag to set desired font: `ttyd.nerd -t fontFamily="JetBrains, SarasaMono"`  

![screenshot](https://github.com/tsl0922/ttyd/raw/main/screenshot.gif)
