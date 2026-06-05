## Installing
The base of the design system it's css.
- colors.css
- typographic.css
- properties.css
- shapes.css
- skin.css
- bootstrap.css
- immersive_scroll.css

Instead of passing a stylesheet to a scene, this lib uses a different approach 
He manages every stylesheet as a <code>enum</code> to injet it in the scene.
The class to do that is a static <code>ThemeProvider</code> see a call.

```java
   ...
    ThemeProvider.install(scene, Css.DEFAULT);
   // The Css.DEFAULT is a enum with all mentioned classes above
```

That is works like
```java
           scene.getStylesheets().addAll(
                getClass().getResource("/css/colors.css").toExternalForm(),
                getClass().getResource("/css/typographic.css").toExternalForm(),
                getClass().getResource("/css/properties.css").toExternalForm(),
                getClass().getResource("/css/shapes.css").toExternalForm(),
                getClass().getResource("/css/skin.css").toExternalForm(),
                getClass().getResource("/css/bootstrap.css").toExternalForm(),
                getClass().getResource("/css/immersive_scroll.css").toExternalForm()
        );
```