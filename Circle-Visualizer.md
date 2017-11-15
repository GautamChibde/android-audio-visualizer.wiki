![Alt text](https://media.giphy.com/media/xT1Ra7uWKuV1g23Ruw/giphy.gif)  

## Usage

``` xml
<com.chibde.audiovisulaizer.visualizer.CircleVisualizer
        android:id="@+id/visualizer"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/
```

in your java class

``` java
CircleVisualizer circleVisualizer = findViewById(R.id.visualizer);
mediaPlayer = MediaPlayer.create(this, R.raw.you_music);

// set custom color to the line.
circleVisualizer.setColor(ContextCompat.getColor(this, R.color.you_color));

// Customize the size of the circle. by defalut multipliers is 1.
circleVisualizer.setRadiusMultiplier(1.2f);

// set the line with for the visualizer between 1-10 default 1.
circleVisualizer.setStrokeWidth(1);

// Set you media player to the visualizer. 
circleVisualizer.setPlayer(mediaPlayer);
```