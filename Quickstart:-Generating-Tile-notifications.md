First, add the namespace declaration for Tiles (and add a reference to NotificationsExtensions if you haven't yet)...

    using NotificationsExtensions.Tiles;

Then, create your binding content

    TileBindingContentAdaptive bindingContent = new TileBindingContentAdaptive()
    {
        PeekImage = new TileImageSource("Assets/PeekImage.jpg"),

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

*In most cases, you should generate binding content for each specific tile size*

Then generate a *TileBinding* object, which will contain your previously created tile binding content...

    TileBinding binding = new TileBinding()
    {
        Branding = TileBranding.NameAndLogo,

        DisplayName = "Custom name",

        Content = bindingContent
    };

*In most cases, you should generate bindings for each specific tile size*

Now generate a *TileContent* object, which will host your *TileBinding* object. In this scenario, we're using the same binding for every tile size (except Small, which we've omitted). In the real world, you'll probably want to have separate tile bindings for each size. It's often a good idea to use the Iconic template for your Small tile.

    TileContent content = new TileContent()
    {
        Visual = new TileVisual()
        {
            TileMedium = binding,
            TileWide = binding,
            TileLarge = binding
        }
    };

Finally, you can retrieve the XML from the *TileContent* object and use it in a WinRT *TileNotification*!

    XmlDocument doc = content.GetXml();

    // Generate WinRT notification
    new TileNotification(doc);

Alternatively, if you're on a server sending push notifications, you can get the XML as a string to push down to the channel.

    string xml = content.GetContent();

The generated XML looks something like...

    <?xml version="1.0" encoding="utf-8"?>
    <tile>
        <visual>
            <binding template="TileMedium" branding="nameAndLogo" displayName="Custom name">
                <image src="Assets/PeekImage.jpg" placement="peek" />
                <text hint-style="body">Notifications Extensions</text>
                <text hint-style="captionSubtle" hint-wrap="True">Generate notifications easily!</text>
            </binding>
            <binding template="TileWide" branding="nameAndLogo" displayName="Custom name">
                <image src="Assets/PeekImage.jpg" placement="peek" />
                <text hint-style="body">Notifications Extensions</text>
                <text hint-style="captionSubtle" hint-wrap="True">Generate notifications easily!</text>
            </binding>
            <binding template="TileLarge" branding="nameAndLogo" displayName="Custom name">
                <image src="Assets/PeekImage.jpg" placement="peek" />
                <text hint-style="body">Notifications Extensions</text>
                <text hint-style="captionSubtle" hint-wrap="True">Generate notifications easily!</text>
            </binding>
        </visual>
    </tile>