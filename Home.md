# Welcome to the glad wiki! 😀

## Starting
Let's direct to the code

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

StackPane puts its children by default in center.  
The ``ThemeProvider`` line is the target, it's a simple static class that install a bunch of css files to the scene.  
