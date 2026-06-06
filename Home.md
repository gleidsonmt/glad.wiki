# Welcome to the glad wiki! 😀

## Starting
I've been creating some personal projects around the years, I have my favorite frameworks, libraries and apis.  
On React, I just love tailwind, on flutter scaffolding and go on.  
But I've been really getting in trouble when talking about JavaFx.  
Every time I started a new project I took some time to setting, that's really annoying.  
To change that I decide to make a project where my libs are together.

## Css
I like css.. but creating a longer master.css file is not readable, and hard to maintain.  
Creating many css files is most terrible, making CSS changes can be affect the whole project, and casuse more work to find it.

My solution is way to put all necessary files together and pass optional, using a design system to maintain consistency.  
Go on [Design System](Design system link).



[//]: # (Starting with CSS files, my implementation involves enums every a design system is based on advanced guidelines by google.  )

[//]: # (The every component uses this system, they can be combined to create consistency components, pages etc.   )

[//]: # (So for things like responsive, alert system a root class is used.  )

[//]: # (The [DashboardFx]&#40;link&#41; explore this components)

[//]: # ()
[//]: # (***)

[//]: # (![HomePage]&#40;https://raw.githubusercontent.com/gleidsonmt/glad/refs/heads/dev/wall/homepage.png&#41;)

[//]: # (***)

[//]: # ()
[//]: # (Let's direct to the code, it's a simple stack pane.)

[//]: # (I divide the methods that create components.)

[//]: # (```java)

[//]: # ()
[//]: # (public class HomePage extends StackPane {)

[//]: # ()
[//]: # (    public HomePage&#40;&#41; {)

[//]: # (        this.getStyleClass&#40;&#41;.addAll&#40;"padding-20"&#41;;)

[//]: # (        getChildren&#40;&#41;.setAll&#40;createScroll&#40;&#41;&#41;;)

[//]: # (    })

[//]: # ()
[//]: # (    private ScrollPane createScroll&#40;&#41; {)

[//]: # (        ScrollPane scroll = new ScrollPane&#40;createBody&#40;&#41;&#41;;)

[//]: # (        scroll.setFitToWidth&#40;true&#41;;)

[//]: # (        scroll.setFitToHeight&#40;true&#41;;)

[//]: # (        return scroll;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createBody&#40;&#41; {)

[//]: # (        return new VBox&#40;createNav&#40;&#41;, createWrapper&#40;&#41;&#41;;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createNav&#40;&#41; {)

[//]: # (        GridPane grid = new GridPane&#40;&#41;;)

[//]: # ()
[//]: # (        Node links = createLinks&#40;&#41;;)

[//]: # (        Node logo = createLogo&#40;&#41;;)

[//]: # (        Node loginLink = createLoginLink&#40;&#41;;)

[//]: # ()
[//]: # (        grid.getChildren&#40;&#41;.addAll&#40;logo, links, loginLink&#41;;)

[//]: # ()
[//]: # (        GridPane.setConstraints&#40;logo, 0, 0&#41;;)

[//]: # (        GridPane.setConstraints&#40;links, 1, 0&#41;;)

[//]: # (        GridPane.setConstraints&#40;loginLink, 2, 0&#41;;)

[//]: # ()
[//]: # (        GridPane.setHalignment&#40;logo, HPos.LEFT&#41;;)

[//]: # (        GridPane.setHalignment&#40;loginLink, HPos.RIGHT&#41;;)

[//]: # (        GridPane.setHgrow&#40;links, Priority.ALWAYS&#41;;)

[//]: # (        return grid;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createWrapper&#40;&#41; {)

[//]: # (        VBox box = new VBox&#40;createAnnouncement&#40;&#41;, createTitle&#40;&#41;, createLegend&#40;&#41;, createActions&#40;&#41;&#41;;)

[//]: # (        box.setSpacing&#40;20&#41;;)

[//]: # (        box.setAlignment&#40;Pos.CENTER&#41;;)

[//]: # (        VBox.setVgrow&#40;box, Priority.ALWAYS&#41;;)

[//]: # (        return box;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createLinks&#40;&#41; {)

[//]: # (        Hyperlink features = new Hyperlink&#40;"Features"&#41;;)

[//]: # (        Hyperlink company = new Hyperlink&#40;"Company"&#41;;)

[//]: # (        Hyperlink marketplace = new Hyperlink&#40;"Marketplace"&#41;;)

[//]: # ()
[//]: # (        Hyperlink product = new Hyperlink&#40;"Product"&#41;;)

[//]: # ()
[//]: # (        TilePane box = new TilePane&#40;product, features, company, marketplace&#41;;)

[//]: # (        box.getChildren&#40;&#41;.forEach&#40;el -> el.getStyleClass&#40;&#41;.addAll&#40;"h5"&#41;&#41;;)

[//]: # (        box.setAlignment&#40;Pos.CENTER&#41;;)

[//]: # (        return box;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createLogo&#40;&#41; {)

[//]: # (        AvatarView avatar = new AvatarView&#40;&#41;;)

[//]: # (        avatar.setImage&#40;Assets.getImage&#40;"logo_128.png"&#41;&#41;;)

[//]: # (        return avatar;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createAnnouncement&#40;&#41; {)

[//]: # (        Text text = new Text&#40;"Announcing our next round of funding."&#41;;)

[//]: # (        text.getStyleClass&#40;&#41;.addAll&#40;"h4", "font-instagram"&#41;;)

[//]: # (        HBox box = new HBox&#40;new TextFlow&#40;text&#41;, createLoginLink&#40;&#41;&#41;;)

[//]: # (        box.setMaxSize&#40;Region.USE_PREF_SIZE, Region.USE_PREF_SIZE&#41;;)

[//]: # (        box.getStyleClass&#40;&#41;.addAll&#40;"padding-10", "border-2", "border-light-gray-2", "round", "align-center"&#41;;)

[//]: # (        return box;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createLoginLink&#40;&#41; {)

[//]: # (        Hyperlink login = new Hyperlink&#40;"Login"&#41;;)

[//]: # (        login.getStyleClass&#40;&#41;.addAll&#40;"h5", "display-right", "min-w-100"&#41;;)

[//]: # (        login.setGraphic&#40;new SVGIcon&#40;Icon.ARROW_RIGHT_ALT&#41;&#41;;)

[//]: # (        return login;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createLegend&#40;&#41; {)

[//]: # (        return createText&#40;"Anim aute id magna aliqua ad ad non deserunt sunt. Qui irure qui lorem cupidatat commodo. Elit sunt amet fugiat veniam occaecat fugiat aliqua.")

[//]: # (                , ""&#41;;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createTitle&#40;&#41; {)

[//]: # (        return createText&#40;"Data to enrich your online business", "h2", "bold"&#41;;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createText&#40;String _text, String... classes&#41; {)

[//]: # (        Text text = new Text&#40;_text&#41;;)

[//]: # (        text.getStyleClass&#40;&#41;.addAll&#40;classes&#41;;)

[//]: # (        TextFlow textFlow = new TextFlow&#40;text&#41;;)

[//]: # (        textFlow.setTextAlignment&#40;TextAlignment.CENTER&#41;;)

[//]: # (        textFlow.setMaxSize&#40;Region.USE_PREF_SIZE, Region.USE_PREF_SIZE&#41;;)

[//]: # (        return textFlow;)

[//]: # (    })

[//]: # ()
[//]: # (    private Node createActions&#40;&#41; {)

[//]: # (        HBox box = new HBox&#40;&#41;;)

[//]: # (        box.getStyleClass&#40;&#41;.addAll&#40;"align-center", "spacing-5"&#41;;)

[//]: # (        Button button = new Button&#40;"Get Started"&#41;;)

[//]: # (        button.getStyleClass&#40;&#41;.addAll&#40;"radius-5"&#41;;)

[//]: # (        Hyperlink hyperlink = new Hyperlink&#40;"Learn More"&#41;;)

[//]: # (        box.getChildren&#40;&#41;.setAll&#40;button, hyperlink&#41;;)

[//]: # (        box.setMaxSize&#40;Region.USE_PREF_SIZE, Region.USE_PREF_SIZE&#41;;)

[//]: # (        return box;)

[//]: # (    })

[//]: # (})

[//]: # (```)

[//]: # (The ``ThemeProvider`` line is the target, it's a simple static class that install a bunch of CSS files to the scene.  )

[//]: # (The rest of the code is well knowing by community except for the class Assets that get the logo.  )

[//]: # (It's equal to use ``new Image&#40;getClass&#40;&#41;.getResource&#40;"img.png"&#41;.toExternalForm&#40;&#41;&#41;;``  )

[//]: # (Underground ThemeProvider add css files and the components have classes that matches.)

[//]: # ()
[//]: # (## 🚀 Start the app.)

[//]: # (```java)

[//]: # (public class App extends Application {)

[//]: # ()
[//]: # (    @Override)

[//]: # (    public void start&#40;Stage stage&#41; throws IOException {)

[//]: # (        Scene scene = new Scene&#40;new HomePage&#40;&#41;, 800, 600&#41;;)

[//]: # (        ThemeProvider.install&#40;scene, Css.ALL&#41;;)

[//]: # (        stage.setScene&#40;root&#41;;)

[//]: # (        stage.show&#40;&#41;;)

[//]: # (    })

[//]: # (})

[//]: # (```)