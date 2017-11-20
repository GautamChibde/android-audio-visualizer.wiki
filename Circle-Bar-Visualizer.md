![Alt text](https://media.giphy.com/media/xUNd9W8BqFSia9UjYs/giphy.gif)

## usage

add **CircleBarVisualizer** to you XML layout.

``` xml

<com.chibde.audiovisulaizer.visualizer.CircleBarVisualizer
        android:id="@+id/visualizer"
        android:layout_width="match_parent"
        android:layout_height="250dp"/>

```

In your java class

``` java
CircleBarVisualizer circleBarVisualizer = findViewById(R.id.visualizer);
mediaPlayer = MediaPlayer.create(this, R.raw.you_music);

// set custom color to the line.
circleBarVisualizer.setColor(ContextCompat.getColor(this, R.color.your_color));

// Set you media player to the visualizer. 
circleBarVisualizer.setPlayer(mediaPlayer);
```