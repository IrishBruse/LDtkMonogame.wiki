For more detailed documentation go [here](https://github.com/IrishBruse/LDtkMonogame/wiki)

Sample code

```C#
Project projectFile;

override void Initialize()
{
    projectFile = new Project(spriteBatch, "PATH TO THE LDTK FILE");
    projectFile.Render(0);
    base.Initialize();
}

override void Draw(GameTime gameTime)
{
    Level level = projectFile.Levels[0];
    GraphicsDevice.Clear(level.BgColor);

    spriteBatch.Begin(samplerState: SamplerState.PointClamp);
    {
        for(int i = level.layers.Length - 1; i >= 0; i--)
        {
            if(activeLayers[i] == true)
            {
                spriteBatch.Draw(level.layers[i], Vector2.Zero, Color.White);
            }
        }
    }
    spriteBatch.End();

    base.Draw(gameTime);
}
```