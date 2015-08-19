NotificationsExtensions for Windows 10 fully supports adaptive and interactive toast notifications. It does not support the legacy toast templates since there's no reason to use those in Windows 10. If you need those, you could download the Windows 8 source code of NotificationsExtensions.

## Quickstart: Generating toast notifications

First, add the namespace declaration for Toasts (and add a reference to NotificationsExtensions if you haven't yet)...

    using NotificationsExtensions.Toasts;

Then, generate your toast content

    ToastContent content = new ToastContent()
    {
        Visual = new ToastVisual()
        {
            TitleText = new ToastText()
            {
                Text = "New message from Lei"
            },

            BodyTextLine1 = new ToastText()
            {
                Text = "NotificationsExtensions is great!"
            },

            AppLogoOverride = new ToastAppLogo()
            {
                Crop = ToastImageCrop.Circle,
                Source = new ToastImageSource("http://messageme.com/lei/profile.jpg")
            }
        },
                
        Actions = new ToastActionsCustom()
        {
            Inputs =
            {
                new ToastTextBox("tbReply")
                {
                    PlaceholderContent = "Type a response"
                }
            },

            Buttons =
            {
                new ToastButton("reply", "reply")
                {
                    ActivationType = ToastActivationType.Background,
                    ImageUri = "Assets/QuickReply.png",
                    TextBoxId = "tbReply"
                }
            }
        },
                
        Audio = new ToastAudio()
        {
            Src = new Uri("ms-winsoundevent:Notification.IM")
        },

        Launch = "lei"
    };