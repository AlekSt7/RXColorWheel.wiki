# Examples of different variations of xml attributes

You can create different combinations of your RXColorWheel views using XML attributes, below are some examples of possible layout:

* Material design
```xml
    <com.example.rxcolorwheel.RXColorWheel
        android:id="@+id/MaterialColorPicker"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:isExColorPointer = "false"
        app:colorRingRad = "0.44"
        app:backgroundRad = "0.35"
        app:isColorPointerShadow = "false"
        app:bgColor = "#579C9C9C"
        app:isShadow = "false"
        app:isPointerLine = "false"
        app:isPlacemarks = "false"
        app:colorPointerRad = "0.30"
        app:colorRingThickness = "0.03"
        app:isPointerShadow = "true"
        app:pointerRad = "0.10"
        />
```

* Alternative design

```xml
    <com.example.rxcolorwheel.RXColorWheel
        android:id="@+id/AlternativeColorPicker"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:colorRingRad = "0.37"
        app:isExColorPointer = "false"
        app:isBackground = "false"
        app:isPointerLine = "false"
        app:isPlacemarks = "false"
        app:colorPointerRad = "0.27"
        app:colorRingThickness = "0.37"
        app:pointerRad = "0.085"
        app:isPointerOutline = "false"
        app:isPointerCustomColor = "true"
        app:colorPointerCustomColor = "#F1F1F1"
        app:isColorPointerShadow = "false"
        app:isPointerShadow = "true"
        app:badge = "YOUR_DRAWABLE_IMAGE_PATH"/>
```

* Default view:

```xml
    <com.example.rxcolorwheel.RXColorWheel
        android:id="@+id/RxColorPicker"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
```

# Example of use in code

```java

 TextView color_text = findViewById(R.id.your_id_here);

 RXColorWheel colorPicker = findViewById(R.id.your_id_here);

 colorPicker.setColorPalette(new int[]{Color.RED, Color.BLUE, Color.CYAN, Color.YELLOW});

 alternativePicker.setColorChangeListener(new RXColorWheel.ColorChagneListener() {
            @Override
            public void onColorChanged(int color) {
                bg.setColor(color);
                color_text.setText(String.format("#%06X", (0xFFFFFF & color)));
            }

            @Override
            public void firstDraw(int color) {
                bg.setColor(color);
                color_text.setText(String.format("#%06X", (0xFFFFFF & color)));
            }
        });

```