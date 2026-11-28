# How to use it?

```
waydroid init -c https://solazdev.github.io/waydroid_ota/system -v https://solazdev.github.io/waydroid_ota/vendor
```

# How it's made

I am making builds locally, using my [Waydroid Image Builder Script](https://codeberg.org/SolAZDev/waydroid-eOS-build-script), after building the relevant images, I then use the BuildOTA script on this repository to prepare the update. 

Should you want to fork this for your own builds, please note I had written it with the Github CLI in mind. Because, I refuse to abuse Codeberg's storage, but you are free to modify this script, should you redistribute, kindly provide credit to the relevant people :heart:

