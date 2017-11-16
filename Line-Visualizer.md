![Alt text](https://media.giphy.com/media/xUNda7SWNfxsrVVfVe/giphy.gif)  

## usage

add **LineVisualizer** to you xml layout.

``` xml

<com.chibde.audiovisulaizer.visualizer.LineVisualizer
        android:id="@+id/visualizer"
        android:layout_width="match_parent"
        android:layout_height="250dp"/>

```

In your java class

``` java
LineVisualizer lineVisualizer = findViewById(R.id.visualizer);
mediaPlayer = MediaPlayer.create(this, R.raw.you_music);

// set custom color to the line.
lineVisualizer.setColor(ContextCompat.getColor(this, R.color.your_color));

// set the line with for the visualizer between 1-10 default 1.
lineVisualizer.setStrokeWidth(1);

// Set you media player to the visualizer. 
lineVisualizer.setPlayer(mediaPlayer);
```