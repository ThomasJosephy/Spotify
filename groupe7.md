 Il semble que la gestion du travail en groupe s'est bien déroulée pendant tout le projet. Pouvez vous expliquer en quelques mots votre méthodologie et en quoi elle s'écarte de celle vue au cours ?

 ---

 Dans votre rapport d'implémentation, vous parlez d'injection de dépendance. Expliquez ce concept et comment vous l'avez utilisé dans le projet.

 ---

 Dans models.Song, comment la méthode `setImagePath` (ligne 247) peut être amélioré?

 ```java
    public void setImagePath(String imagePath) {
    this.imagePath = imagePath != null ? imagePath : "src/main/resources/img/no-cover/no-cover1.jpg";
}
```

---

Discutez du fait que tous les éléments soient statiques dans `ulb.utils.I18n`.

```java
package ulb.utils;

import ulb.exceptions.songs.SQLExceptionHandler;
import ulb.services.accounts.LanguageService;
import java.util.ResourceBundle;

public class I18n {
    private static final LanguageService languageService = new LanguageService();

    public static void setLanguage(String language) throws SQLExceptionHandler {
        languageService.updateLanguage(language);
    }

    public static String get(String key, Object... args) {
        return languageService.getMessage(key, args);
    }

    public static LanguageService getService() {
        return languageService;
    }

    public static ResourceBundle getBundle(){
        return languageService.getBundle();
    }

    public static String getLanguage(){
        return languageService.getLanguage();
    }

    public static void updateLanguage(String language) throws SQLExceptionHandler{
        languageService.updateLanguage(language);
    }
}
```

---

Expliquer comme fonctionne `LyricsSynchronizer` et son utilisation dans `ulb.controllers.playboxes.LyricsDisplayController#displayLyrics`.

```java LyricsSynchronizer
package ulb.services;

import javafx.animation.Animation;
import javafx.animation.KeyFrame;
import javafx.animation.Timeline;
import javafx.util.Duration;
import ulb.models.LyricLine;
import ulb.models.Lyrics;
import ulb.utils.TimeProvider;

import java.util.List;
import java.util.function.Consumer;

public class LyricsSynchronizer {

    private final Lyrics lyrics;
    private final TimeProvider timeProvider;
    private final Consumer<String> lyricsLabel;
    private int currentLineIndex = -1;
    private Timeline timeline;

    public LyricsSynchronizer(Lyrics lyrics, TimeProvider timeProvider, Consumer<String> lyricsLabel) {
        this.lyrics = lyrics;
        this.timeProvider = timeProvider;
        this.lyricsLabel = lyricsLabel;
    }

    public void start() {
        timeline = new Timeline(
                new KeyFrame(Duration.millis(100), event -> updateLyrics())
        );
        timeline.setCycleCount(Animation.INDEFINITE);
        timeline.play();
    }

    public void stop() {
        if (timeline != null) {
            timeline.stop();
        }
    }

    public void updateLyrics() {
        long currentTime = (long) timeProvider.getCurrentTimeMillis();
        updateLyricsAtTime(currentTime);
    }

    private void updateLyricsAtTime(long currentTime) {
        List<LyricLine> lines = lyrics.getLines();
        int newIndex = -1;
        for (int i = 0; i < lines.size(); i++) {
            if (lines.get(i).getTimeLine() <= currentTime) {
                newIndex = i;
            } else {
                break;
            }
        }
        if (newIndex != currentLineIndex && newIndex >= 0) {
            currentLineIndex = newIndex;
            lyricsLabel.accept(lines.get(currentLineIndex).getTextLine());
        }
    }
}
```

```java LyricsDisplayController
private void displayLyrics(boolean isDynamicMode, Lyrics lyrics, LyricsDisplayView lyricsDisplayView) {
    if (isDynamicMode) {
        synchronizer = new LyricsSynchronizer(
                lyrics,
                () -> mediaPlayer.getCurrentTime().toMillis(),
                lyric -> {
                    lyricsLabel = lyric;
                    lyricsDisplayView.showSingleLyric(lyricsLabel);
                }
        );
        synchronizer.start();
    } else {
        lyricsDisplayView.showLyrics(lyrics.getLyricsText());
    }
}
```

---

Le chargement des FXML est très redondant (21 recopies). Comment faire mieux ?

---

Expliquez la séparation entre models, managers, services et repositories.

---

Expliquez comment vous avez implémenté les DTO et leur utilité.

---

Pourquoi `ulb.controllers.PlayerController#songFinished` est un `BooleanProperty` et non un `boolean` ?

```java
public class PlayerController implements PlayerView.PlayerListener,
        SearchBarCellController.PlayerViewControllerAccess,
        SongBoxController.PlayerViewControllerAccess, NowPlayingBoxController.NowPayingBoxControllerListener {
    private final BooleanProperty songFinished = new SimpleBooleanProperty(false);
    private final NowPlayingBoxController nowPlayingBoxController = new NowPlayingBoxController();
    private MediaPlayer mediaPlayer;
    private Song currentSong;
    private Double currentVolume = 50.0;
    private PlayerView playerView;
    private Parent playerViewParent;
    private CollectionControllerAccess collectionControllerAccess;
    private BigCoverManagerAccess bigCoverManagerAccess;
    // ....

}
```

---

Comment pourrait-on améliorer la qualité du code de `ulb.views.PopupView#PopupView` ? 

```java
public class PopupView {

    public PopupView(String titleKey, String messageKey, PopupType type) {
        ResourceBundle bundle = I18n.getBundle();
        if (type == PopupType.SUCCESS) {
            String title = bundle.getString(titleKey);
            String message = bundle.getString(messageKey);
            show(title, message, type);
        } else {
            show(bundle.getString(titleKey), messageKey, type);
        }
    }

    /**
     * Displays an error popup with the given title and message.
     *
     * @param title   The title of the error popup.
     * @param message The message to display in the error popup.
     */
    private void show(String title, String message, PopupType type) {
        Alert alert = new Alert(Alert.AlertType.NONE);
        if (type == PopupType.ERROR) {
            alert = new Alert(Alert.AlertType.ERROR);
        }

        alert.setTitle(title);
        alert.setHeaderText(null);
        alert.setContentText(message);
        alert.getButtonTypes().setAll(ButtonType.OK);
        setStyle(alert);
        alert.showAndWait();
    }
    //...
}
```
