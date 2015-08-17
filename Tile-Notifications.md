Tile notifications in Windows 10 support adaptive tile templates, in addition to the legacy templates. There are also a few special adaptive templates that are also supported.

NotificationsExtensions fully supports adaptive tile templates and special adaptive templates. It does not support the legacy tile templates (other than the Iconic template) since we do not recommend using these legacy templates anymore. If you need those, you could download the Windows 8 source code of NotificationsExtensions.

## Supported tile binding content choices

You can specify your tile's size-specific content with a number of different tile binding content choices...

- **Adaptive Tile templates**: Used via *TileBindingContentAdaptive*. To learn more about adaptive, [click here](http://blogs.msdn.com/b/tiles_and_toasts/archive/2015/06/30/adaptive-tile-templates-schema-and-documentation.aspx)

- **Iconic Tile template**: Used via *TileBindingContentIconic*. To learn more about the iconic template, [click here](http://blogs.msdn.com/b/tiles_and_toasts/archive/2015/07/31/iconic-tile-template-for-windows-10.aspx)

- **Special Tile templates**: Special adaptive templates for Contact, People, and Photos that provide unique animations and layouts. Used via *TileBindingContentContact*, *TileBindingContentPeople*, and *TileBindingContentPhotos*.

## Quickstart: Generating tile notifications

First, add the namespace declaration for Tiles (and add a reference to NotificationsExtensions if you haven't yet)...

    using NotificationsExtensions.Tiles;

Then, create your binding content

    TileBindingContentAdaptive bindingContent = new TileBindingContentAdaptive()
    {
        PeekImage = new TileImageSource("Assets\PeekImage.jpg"),

        Children =
        {
            new TileText()
            {
                Text = "Notifications Extensions",
                Style = TileTextStyle.Body
            },

            new TileText()
            {
                Text = "Generate notifications easily!",
                Wrap = true,
                Style = TileTextStyle.CaptionSubtle
            }
        }
    };