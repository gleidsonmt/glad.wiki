# Welcome to the glad wiki! 😀

## Starting
Let's direct to the code

![HomePage](https://raw.githubusercontent.com/gleidsonmt/glad/refs/heads/dev/wall/homepage.png)
That's the goal.


```java
import io.github.gleidsonmt.dashboardfx.utils.Assets;

public class HomePage extends StackPane {

    public HomePage() {
        this.getStyleClass().addAll("padding-20");
        getChildren().setAll(createScroll());
    }

    private ScrollPane createScroll() {
        ScrollPane scroll = new ScrollPane(createBody());
        scroll.setFitToWidth(true);
        scroll.setFitToHeight(true);
        return scroll;
    }

    private Node createBody() {
        return new VBox(createNav(), createWrapper());
    }

    private Node createNav() {
        GridPane grid = new GridPane();

        Node links = createLinks();
        Node logo = createLogo();
        Node loginLink = createLoginLink();

        grid.getChildren().addAll(logo, links, loginLink);

        GridPane.setConstraints(logo, 0, 0);
        GridPane.setConstraints(links, 1, 0);
        GridPane.setConstraints(loginLink, 2, 0);

        GridPane.setHalignment(logo, HPos.LEFT);
        GridPane.setHalignment(loginLink, HPos.RIGHT);
        GridPane.setHgrow(links, Priority.ALWAYS);
        return grid;
    }

    private Node createWrapper() {
        VBox box = new VBox(createAnnouncement(), createTitle(), createLegend(), createActions());
        box.setSpacing(20);
        box.setAlignment(Pos.CENTER);
        VBox.setVgrow(box, Priority.ALWAYS);
        return box;
    }

    private Node createLinks() {
        Hyperlink features = new Hyperlink("Features");
        Hyperlink company = new Hyperlink("Company");
        Hyperlink marketplace = new Hyperlink("Marketplace");

        Hyperlink product = new Hyperlink("Product");

        TilePane box = new TilePane(product, features, company, marketplace);
        box.getChildren().forEach(el -> el.getStyleClass().addAll("h5"));
        box.setAlignment(Pos.CENTER);
        return box;
    }

    private Node createLogo() {
        AvatarView avatar = new AvatarView();
        avatar.setImage(Assets.getImage("logo_128.png"));
        return avatar;
    }

    private Node createAnnouncement() {
        Text text = new Text("Announcing our next round of funding.");
        text.getStyleClass().addAll("h4", "font-instagram");
        HBox box = new HBox(new TextFlow(text), createLoginLink());
        box.setMaxSize(Region.USE_PREF_SIZE, Region.USE_PREF_SIZE);
        box.getStyleClass().addAll("padding-10", "border-2", "border-light-gray-2", "round", "align-center");
        return box;
    }

    private Node createLoginLink() {
        Hyperlink login = new Hyperlink("Login");
        login.getStyleClass().addAll("h5", "display-right", "min-w-100");
        login.setGraphic(new SVGIcon(Icon.ARROW_RIGHT_ALT));
        return login;
    }

    private Node createLegend() {
        return createText("Anim aute id magna aliqua ad ad non deserunt sunt. Qui irure qui lorem cupidatat commodo. Elit sunt amet fugiat veniam occaecat fugiat aliqua."
                , "");
    }

    private Node createTitle() {
        return createText("Data to enrich your online business", "h2", "bold");
    }

    private Node createText(String _text, String... classes) {
        Text text = new Text(_text);
        text.getStyleClass().addAll(classes);
        TextFlow textFlow = new TextFlow(text);
        textFlow.setTextAlignment(TextAlignment.CENTER);
        textFlow.setMaxSize(Region.USE_PREF_SIZE, Region.USE_PREF_SIZE);
        return textFlow;
    }

    private Node createActions() {
        HBox box = new HBox();
        box.getStyleClass().addAll("align-center", "spacing-5");
        Button button = new Button("Get Started");
        button.getStyleClass().addAll("radius-5");
        Hyperlink hyperlink = new Hyperlink("Learn More");
        box.getChildren().setAll(button, hyperlink);
        box.setMaxSize(Region.USE_PREF_SIZE, Region.USE_PREF_SIZE);
        return box;
    }
}
```
The ``ThemeProvider`` line is the target, it's a simple static class that install a bunch of css files to the scene.
The rest of the code is well knowing by community except, I add the class Assets that get the logo.
It's equal to use ``new Image(getClass().getResource("img.png").toExternalForm());``
Underground ThemeProvider add css files and the components have classes that matches.


```java
import io.github.gleidsonmt.glad.base.Root;
import io.github.gleidsonmt.glad.theme.Css;
import io.github.gleidsonmt.glad.theme.ThemeProvider;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.StackPane;

public class App extends Application {

    @Override
    public void start(Stage stage) throws IOException {
        StackPane body = new StackPane(new Label("Welcome to Glad."));
        Scene scene = new Scene(body, 800, 600);
        ThemeProvider.install(scene, Css.DEFAULT);
        stage.setScene(root);
        stage.show();
    }
}
```