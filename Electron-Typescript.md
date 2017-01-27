Adding electron typings for typescript: 

```
# Install Typings CLI utility.
npm install typings --global
```
# Install electron typings.
For the moment there is not really an official electron typings (or it's not up-to-date). So, you can use one that is # the most up-to-date.
```
typings install electron=https://gist.githubusercontent.com/MarshallOfSound/8b1b1aa0773fab1a9178cc2d1025dadd/raw/fb792e7b66751b48865860cf520c82e61e2dc69f/electron.d.ts --save --global
```
This typings are from [MarshallOfSound/electron.d.ts](https://gist.github.com/MarshallOfSound/8b1b1aa0773fab1a9178cc2d1025dadd)