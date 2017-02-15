Install the extension to your application via either of the methods detailed below (Git submodule / CommandBox) and then enable the extension by opening up the Preside developer console and entering:

```
extension enable preside-ext-mailgun
reload all
```

### CommandBox (box.json) method

From the root of your application, type the following command:

```
box install preside-ext-mailgun
```

### Git Submodule method

From the root of your application, type the following command:

```
git submodule add https://github.com/pixl8/preside-ext-mailgun.git application/extensions/preside-ext-mailgun
```