First of all, you have to **tag all of your animations**:

![image](https://github.com/ShadowMario/FNF-PsychEngine/assets/44785097/969e4710-5ee8-46a4-b085-5241843eee24)
![image](https://github.com/ShadowMario/FNF-PsychEngine/assets/44785097/801b5a59-61b1-494a-8a44-ca1b4de294f3)

Now you can **export it**, go to `File > Export Sprite Sheet`:

![image](https://github.com/ShadowMario/FNF-PsychEngine/assets/44785097/0cf04206-b041-4a36-829f-eaf03698b62d)

Now, **change all of the squares marked in red**, here's the Item Filename text `{tag}{tagframe0000}`:

![image](https://github.com/ShadowMario/FNF-PsychEngine/assets/44785097/7096d1f5-3bdf-4af4-8ed1-5753deb22233)

You should now be able to import it in-game on Character Editor just like how you do it with Animate .fla files!

If you want to use it in source code, you can do the following: `spr.frames = Paths.getAsepriteAtlas('file-path')`