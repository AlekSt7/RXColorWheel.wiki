# XML Attributes
This library has many attributes for customizing via XML. Here is a list of XML attrs:
| Attribute | Data type | Description |
|----------------|:---------:|----------------|
|colorPointerRad|float|Radius of color pointer|
|excPointerRad|float|Radius of external color pointer|
|backgroundRad|float|Radius of background|
|bgColor|color|Color of background|
|pointerRad|float|Radius of pointer|
|badgeSize|float|Size of badge|
|colorRingRad|float|Radius of color ring|
|colorRingThickness|float|Thickness of color ring|
|placemarksRad|float|Radius of placemarks|
|placemarksCount|integer|Count of placemarks|
|colorPointerCustomColor|color|User color of color pointer|
|pointerCustomColor|color|User color of pointer|
|isPointerCustomColor|boolean|Whether a custom color is used in the pointer|
|isPointerLine|boolean|Hides or shows the pointer line on view|
|isPointerOutline|boolean|Hides or shows the outline on pointer|
|isPointerShadow|boolean|Hides or shows the shadow on pointer|
|isBackground|boolean|Hides or shows the background on view|
|isExColorPointer|boolean|Hides or shows the external color pointer on view|
|isPlacemarks|boolean|Hides or shows the placemarks on view|
|isPlacemarksRound|boolean|Will a circle be drawn around the placemarks|
|isColorPointer|boolean|Hides or shows the color pointer on view|
|isColorPointerShadow|boolean|Hides or shows a shadow on color pointer|
|isBadge|boolean|Hides or shows the badge on color pointer|
|isRoundBadge|boolean|Makes the badge round|
|isShadow|boolean|Hides or shows the shadow on background|
|stepperMode|boolean|Is stepper mode used. Stepper mode works only when placemarks are on. Allows the pointer to move only along the placemarks|

## Main structure

For a simple understanding of the customization attributes, I depicted the structure of the RXColorWheel elements

# Interfaces

```java
  /** Interface definition for a callback which to be invoked when the color changes. */
  interface ColorChagneListener{

        /**
         * Called when the color changes.
         *
         * @param color The current color.
         */
        void onColorChanged(int color);

        /**
         * Called when the view was rendered for the first time.
         *
         * @param color The current color.
         */
        void firstDraw(int color);
    }

    /** Interface definition for a callback which to be invoked when the buttons are pressed. */
    interface ButtonTouchListener{

        void on_cPointerTouch();

        void on_excPointerTouch();

    }

    /** Interface definition for a callback which to be invoked when switching a step of stepper mode to the next value. */
    interface StepperListener{

        void onStep();

    }
```

# Public methods

| Method | Definition |
|----------------|----------------|
|```boolean setColor(int color)```|Sets color on color wheel. Returns true if the passed color is in the color gamut of the color ring.|
|```void setButtonTouchListener(@NonNull ButtonTouchListener listener)```||
|```void setColorChangeListener(@NonNull ColorChagneListener listener)```||
|```void setStepperListener(@NonNull StepperListener listener)```||
|```void setColorPalette(int colors[])```||
|```void setColorPointer(boolean isColorPointer)```||
|```void setColorPointerCustomColor(int color)```||
|```void setColorPointerCustomColor(String color)```||
|```void setColorPointerCustomColor(boolean isColorPointerCustomColor)```||
|```void setPointerCustomColor(int color)```||
|```void setPointerCustomColor(String color)```||
|```void setPointerCustomColor(boolean isPointerCustomColor)```||
|```void setColorPointerRadius(float colorPointerRadius)```||
|```void setIsBadge(boolean isBadge)```||
|```void setIsRoundBadge(boolean isRoundBadge)```||
|```void setBadgeSize(float badge_size)```||
|```void setImageBitmap(Bitmap bitmap)```||
|```void setImageById(Context context, int drawableId)```||
|```void setIsExColorPointer(boolean isExColor)```||
|```void setExColoPointerRadius(float ExColorPointerRadius)```||
|```void setBackgroundColor(int color)```||
|```void setBackground(boolean background)```||
|```void setPointerLine(boolean isPointerLine)```||
|```void setPointerShadow(boolean pointerShadow)```||
|```void setIsPlacemarks(boolean isPlacemarks)```||
|```void setIsPlacemarksRound(boolean isPlacemarksRound)```||
|```void setPlacemarksCount(int count)```||
|```void setColorRingRadius(float colorRingRadius)```||
|```void setColorRingWidth(float colorRingWidth)```||
|```void setColorPointerShadow(boolean colorPointerShadow)```||
|```void setPointerRadius(float pointerRadius)```||
|```void setPointerOutline(boolean pointerOutline)```||
|```void setStepperMode(boolean stepperMode)```||
|```int[] getColor_palette()```||
|```boolean getIsColorPointer()```||
|```boolean getIsColorPointerCustomColor()```||
|```int getColorPointerCustomColor()```||
|```boolean getIsPointerCustomColor()```||
|```int getPointerCustomColor()```||
|```float getColorPointerRadius()```||
|```boolean getIsBadge()```||
|```boolean getIsRoundBadge()```||
|```float getBadgeSize()```||
|```Bitmap getImageBitmap()```||
|```boolean getIsExColorPointer()```||
|```float getExColoPointerRadius()```||
|```int getBackgroundColor()```||
|```boolean setIsBackground()```||
|```boolean getIsPointerLine()```||
|```boolean getIsPointerShadow()```||
|```boolean getIsPlacemarks()```||
|```boolean getIsPlacemarksRound()```||
|```int getPlacemarksCount()```||
|```float getColorRingRadius()```||
|```float getColorRingWidth()```||
|```boolean getIsColorPointerShadow()```||
|```float getPointerRadius()```||
|```boolean getPointerOutline()```||
|```boolean getStepperMode()```||