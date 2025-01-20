Summary
- Creation
    - [Creating a sprite / shape](#Creating-a-sprite-/-shape)
    - [Creating a sound](#Creating-a-sound)
    - [Creating a text](#Creating-a-text)
- [Usage](#usage)

## Creating a sprite / shape
``` cpp
#include <rengine/RengineGraphics.hpp>

std::shared_ptr<Rengine::Graphics::ASprite> createSprite(const std::string& texture)
{
    Rengine::Graphics::GraphicManager manager = Rengine::Graphics::GraphicManagerSingletone::get();
    Rengine::Graphics::SpriteSpecs specs;

    specs.color = {255, 0, 0};
    specs.opacity = 120;  // sprite is semi-transparent
    specs.texturePath = texture;
    specs.textureScale = {2, 2};
    specs.animation->frameCount = 2;  // animation has 2 frame
    specs.animation->frameDisplacement = {5, 10};  // next animation frame is situated at +5x, +10y on the spritesheet
    specs.animation->frameDuration = 0.08f;  // each frame lasts 0.08 seconds
    specs.animation->frameRectWidthHeight = {25, 30};  // set the sprite's sier instead of the whole texture
    specs.animation->frameRectXY = {20, 30};  // start reading the spritesheet from 20x, 30y

    // Uncomment the folowing lines to create a circle
    // specs.type = Rengine::Graphics::SpriteTypeCircle;
    // specs.shapeData.specifics.circleRadius = 15.0f;
    // specs.shapeData.outlineColor = {0, 255, 0};
    // specs.shapeData.outlineThickness = 5;

    // Uncomment the folowing lines to create a rectangle
    // specs.type = Rengine::Graphics::SpriteTypeRectangle;
    // specs.shapeData.specifics.rectangleSize = {15, 15};
    // specs.shapeData.outlineColor = {0, 0, 255};
    // specs.shapeData.outlineThickness = 2;
    return manager.createSprite(specs);
}
```

## Creating a sound
``` cpp
std::shared_ptr<Rengine::Graphics::ASound> createSound(const std::string& soundPath)
{
    Rengine::Graphics::GraphicManager manager = Rengine::Graphics::GraphicManagerSingletone::get();
    Rengine::Graphics::SoundSpecs specs;

    specs.soundPath = soundPath;
    specs.loop = true;  // sound will loop automatically when over
    specs.volume = 80.0f;
    return manager.createSound(specs);
}

```

## Creating a text

``` cpp
std::shared_ptr<Rengine::Graphics::AText> createText(const std::string& message, const std::string& fontPath)
{
    Rengine::Graphics::GraphicManager manager = Rengine::Graphics::GraphicManagerSingletone::get();
    Rengine::Graphics::TextSpecs specs;

    specs.message = message;
    specs.color = {255, 0, 0};  // message will be red
    specs.fontPath = fontPath;
    specs.style = Rengine::Graphics::TextStyle::TextStyleBold | Rengine::Graphics::TextStyle::TextStyleUnderline;  // message will be bold and underlined
    // specs.style = Rengine::Graphics::TextStyle::TextStyleRegular
    return manager.createText(specs);
}
```

## Usage 

Use the overloaded method `addToRender` to display your sprite or your text.    
Your sound can be play using its `play()` method.
``` cpp
void renderButton(std::shared_ptr<Rengine::Graphics::ASprite> rectangle, std::shared_ptr<Rengine::Graphics::AText> text)
{
    Rengine::Graphics::GraphicManager manager = Rengine::Graphics::GraphicManagerSingletone::get();

    manager.addToRender(rectangle, {500, 500});
    manager.addToRender(text, {500 + 50, 500 + 50});
}

```









