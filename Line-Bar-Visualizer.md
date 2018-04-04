<h1 align="center"> <img src="http://res.cloudinary.com/dvkxfgprc/image/upload/v1511427632/giphy_5_vixwer.gif"></h1>

## Usage

add **LineBarVisualizer** to you xml layout.

``` xml

<com.chibde.audiovisulaizer.visualizer.LineBarVisualizer
        android:id="@+id/visualizer"
        android:layout_width="match_parent"
        android:layout_height="250dp"/>

```

In your java class

``` java
LineBarVisualizer lineBarVisualizer = findViewById(R.id.visualizer);
mediaPlayer = MediaPlayer.create(this, R.raw.you_music);

// set custom color to the line.
lineBarVisualizer.setColor(ContextCompat.getColor(this, R.color.your_color));

// define custom number of bars you want in the visualizer between (10 - 256).
lineBarVisualizer.setDensity(70);

// Set you media player to the visualizer. 
lineBarVisualizer.setPlayer(mediaPlayer.getAudioSessionId());
```

<h1 align="center"> Density greater then 256</h1>
<h1 align="center"> <img src="https://media.giphy.com/media/l4Epd4XHeUjdMlNMA/giphy.gif"></h1>

## Note

Use of the visualizer requires the permission **android.permission.RECORD_AUDIO** so make sure to add it to your manifest file. 