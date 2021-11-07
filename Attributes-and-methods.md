# XML Attributes
This library has many attributes for customizing via XML. Here is a list of XML attrs:
| Attribute | Data type | Description |
|----------------|:---------:|----------------|
|colorPointerRad|float|<a name="1">Radius of color pointer</a>|
|excPointerRad|float|<a name="2">Radius of external color pointer</a>|
|backgroundRad|float|<a name="3">Radius of background</a>|
|bgColor|color|<a name="4">Color of background</a>|
|pointerRad|float|<a name="5">Radius of pointer</a>|
|badgeSize|float|<a name="6">Size of badge</a>|
|colorRingRad|float|<a name="7">Radius of color ring</a>|
|colorRingThickness|float|<a name="8">Thickness of color ring</a>|
|placemarksRad|float|<a name="9">Radius of placemarks</a>|
|placemarksCount|integer|<a name="10">Count of placemarks</a>|
|colorPointerCustomColor|color|<a name="11">User color of color pointer</a>|
|pointerCustomColor|color|<a name="12">User color of pointer</a>|
|isPointerCustomColor|boolean|<a name="13">Whether a custom color is used in the pointer</a>|
|isColorPointerCustomColor|boolean|<a name="14">Whether a custom color is used in the color pointer</a>|
|isPointerLine|boolean|<a name="15">Hides or shows the pointer line on view</a>|
|isPointerOutline|boolean|<a name="16">Hides or shows the outline on pointer</a>|
|isPointerShadow|boolean|<a name="17">Hides or shows the shadow on pointer</a>|
|isBackground|boolean|<a name="18">Hides or shows the background on view</a>|
|isExColorPointer|boolean|<a name="19">Hides or shows the external color pointer on view</a>|
|isPlacemarks|boolean|<a name="20">Hides or shows the placemarks on view</a>|
|isPlacemarksRound|boolean|<a name="21">Will a circle be drawn around the placemarks</a>|
|isColorPointer|boolean|<a name="22">Hides or shows the color pointer on view</a>|
|isColorPointerShadow|boolean|<a name="23">Hides or shows a shadow on color pointer</a>|
|isBadge|boolean|<a name="24">Hides or shows the badge on color pointer</a>|
|isRoundBadge|boolean|<a name="25">Makes the badge round</a>|
|isShadow|boolean|<a name="26">Hides or shows the shadow on background</a>|
|stepperMode|boolean|<a name="27">Is stepper mode used. Stepper mode works only when placemarks are on. Allows the pointer to move only along the placemarks</a>|
|badge|reference|<a name="28">Path to the image used by the badge</a>|


## Main structure

For a simple understanding of the customization attributes, I depicted the structure of the RXColorWheel elements

![color wheel promo en](https://user-images.githubusercontent.com/56515163/140645199-7042cd93-1db0-4c31-96ec-c1f8fda1ff30.png)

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
|```void setButtonTouchListener(@NonNull ButtonTouchListener listener)```|A callback method that takes an implementation of the `ButtonTouchListener` interface|
|```void setColorChangeListener(@NonNull ColorChagneListener listener)```|A callback method that takes an implementation of the `ColorChangeListener` interface|
|```void setStepperListener(@NonNull StepperListener listener)```|A callback method that takes an implementation of the `StepperListener` interface|
|```void setColorPalette(int colors[])```|Sets the color palette on color ring|
|```void setIsColorPointer(boolean isColorPointer)```|Sets the <a href="#22">isColorPointer</a>|
|```void setColorPointerCustomColor(int color)```|Sets the <a href="#11">colorPointerCustomColor</a>|
|```void setColorPointerCustomColor(String color)```|Sets the <a href="#11">colorPointerCustomColor</a>|
|```void setIsColorPointerCustomColor(boolean isColorPointerCustomColor)```|Sets default color of color pointer, if the passed value is true, sets the value of an attribute <a href="#14">isColorPointerCustomColor</a>|
|```void setPointerCustomColor(int color)```|Sets the <a href="#12">pointerCustomColor</a>|
|```void setPointerCustomColor(String color)```|Sets the <a href="#12">pointerCustomColor</a>|
|```void setIsPointerCustomColor(boolean isPointerCustomColor)```|Sets default color of pointer, if the passed value is true, sets the value of an attribute <a href="#13">isPointerCustomColor</a>|
|```void setColorPointerRadius(float colorPointerRadius)```|Sets the <a href="#1">colorPointerRad</a>|
|```void setIsBadge(boolean isBadge)```|Sets the <a href="#24">isBadge</a>|
|```void setIsRoundBadge(boolean isRoundBadge)```|Sets the <a href="#25">isRoundBadge</a>|
|```void setBadgeSize(float badge_size)```|Sets the <a href="#6">badgeSize</a>|
|```void setImageBitmap(Bitmap bitmap)```|Sets the bitmap of image use by <a href="#28">badge</a>|
|```void setImageById(Context context, int drawableId)```|Sets the image by drawable id use by <a href="#28">badge</a>|
|```void setIsExColorPointer(boolean isExColorPointer)```|Sets the <a href="#19">isExColorPointer</a>|
|```void setExColorPointerRadius(float ExColorPointerRadius)```|Sets the <a href="#2">excPointerRad</a>|
|```void setBackgroundColor(int color)```|Sets the <a href="#4">bgColor</a>|
|```void setIsBackground(boolean background)```|Sets the <a href="#18">isBackgorund</a>|
|```void setIsPointerLine(boolean isPointerLine)```|Sets the <a href="#15">isPointerLine</a>|
|```void setIsPointerShadow(boolean isPointerShadow)```|Sets the <a href="#17">isPointerShadow</a>|
|```void setIsPlacemarks(boolean isPlacemarks)```|Sets the <a href="#20">isPlacemarks</a>|
|```void setIsPlacemarksRound(boolean isPlacemarksRound)```|Sets the <a href="#21">isPlacemarksRound</a>|
|```void setPlacemarksCount(int count)```|Sets the <a href="#10">placemarksCount</a>|
|```void setColorRingRadius(float colorRingRadius)```|Sets the <a href="#7">colorRingRad</a>|
|```void setColorRingThickness(float colorRingThickness)```|Sets the <a href="#8">colorRingThickness</a>|
|```void setIsColorPointerShadow(boolean isColorPointerShadow)```|Sets the <a href="#23">isColorPointerShadow</a>|
|```void setPointerRadius(float pointerRadius)```|Sets the <a href="#5">pointerRad</a>|
|```void setIsPointerOutline(boolean isPointerOutline)```|Sets the <a href="#16">isPointerOutline</a>|
|```void setStepperMode(boolean stepperMode)```|Sets the <a href="#27">stepperMode</a>|
|```int[] getColor_palette()```|Returns the color palette used by color ring|
|```boolean getIsColorPointer()```|Returns the <a href="#22">isColorPointer</a>|
|```boolean getIsColorPointerCustomColor()```|Returns the <a href="#14">isColorPointerCustomColor</a>|
|```int getColorPointerCustomColor()```|Returns the <a href="#11">colorPointerCustomColor</a>|
|```boolean getIsPointerCustomColor()```|Returns <a href="#13">isPointerCustomColor</a>|
|```int getPointerCustomColor()```|Returns the <a href="#12">pointerCustomColor</a>|
|```float getColorPointerRadius()```|Returns the <a href="#1">colorPointerRad</a>|
|```boolean getIsBadge()```|Returns the <a href="#24">isBadge</a>|
|```boolean getIsRoundBadge()```|Returns the <a href="#25">isRoundBadge</a>|
|```float getBadgeSize()```|Returns the <a href="#6">badgeSize</a>|
|```Bitmap getImageBitmap()```|Returns the bitmap of the image used by the badge|
|```boolean getIsExColorPointer()```|Returns the <a href="#19">isExColorPointer</a>|
|```float getExColoPointerRadius()```|Returns the <a href="#2">excPointerRad</a>|
|```int getBackgroundColor()```|Returns the <a href="#4">bgColor</a>|
|```boolean getIsBackground()```|Returns the <a href="#18">isBackgorund</a>|
|```boolean getIsPointerLine()```|Returns the <a href="#15">isPointerLine</a>|
|```boolean getIsPointerShadow()```|Returns the <a href="#17">isPointerShadow</a>|
|```boolean getIsPlacemarks()```|Returns the <a href="#20">isPlacemarks</a>|
|```boolean getIsPlacemarksRound()```|Returns the <a href="#21">isPlacemarksRound</a>|
|```int getPlacemarksCount()```|Returns the <a href="#10">placemarksCount</a>|
|```float getColorRingRadius()```|Returns the <a href="#7">colorRingRad</a>|
|```float getColorRingThickness()```|Returns the <a href="#8">colorRingThickness</a>|
|```boolean getIsColorPointerShadow()```|Returns the <a href="#23">isColorPointerShadow</a>|
|```float getPointerRadius()```|Returns the <a href="#5">pointerRad</a>|
|```boolean getIsPointerOutline()```|Returns the <a href="#16">isPointerOutline</a>|
|```boolean getStepperMode()```|Returns the <a href="#27">stepperMode</a>|