## Installing
The base of the design system it's css.
- colors.css
- typographic.css
- properties.css
- shapes.css
- skin.css
- bootstrap.css
- immersive_scroll.css

### ThemeProvider
Instead of passing a stylesheet to a scene, this lib uses a different approach.  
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

It's not the intention to make short but fast to use.

# Colors
### Primary Colors
![PrimaryColors](https://raw.githubusercontent.com/gleidsonmt/glad/refs/heads/dev/wall/primary_colors.png)

Follow the pattern to add a region.
```java
    // 
    var button = new Button();
    // button.getStyleClass().add("bg-[color_name]");
    button.getStyleClass().add("bg-primary");
    
```

Region is the base class for all JavaFX Node controls and all layout containers.  
So manipulating its properties can be applied to another control everywhere.  
For example, the background color of a button can be changed to the primary color as well, or a Label background.
```java
var region = new Region();
// will have the same effect
region.getStyleClass().add("bg-primary");
```

Also can use as a variable
```java
var region = new Region();
//region.setStyle("-fx-backgournd-color: -[color_name];")
region.setStyle("-fx-background-color: -primary;")
```


## Typographic
The typographic uses only two fonts.
Can be called using the same method above.

```java
ThemeProvider.install(scene, Font.Poppins, Font.INSTAGRAM);
```

![typographic](https://raw.githubusercontent.com/gleidsonmt/glad/refs/heads/dev/wall/fonts.png)
![typographic](https://raw.githubusercontent.com/gleidsonmt/glad/refs/heads/dev/wall/headlines.png)

To add a region
```java
var text = new Text();
//text.getStyleClass().add("font-[font_name]")
text.getStyleClass().add("font-instagram");
```