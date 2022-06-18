This article explains how to modify animation patterns for imported GMTs.

## Animation patterns
Patterns are a set of poses that are used to make animation easier. They are usually present in GMT files inside the `motion` folder/par.

Patterns work by defining (at least) two points on the timeline of the animation. Each point contains an index of the pose it represents. When the animation plays in the game, the pose of the first point will be applied on the model, and then as the animation plays, the pose will be *interpolated* (progressively changed) into the pose of the next point. Once it reaches that point, it will exactly look like that point's pose. This was, some common animation (such as hand animation) can be easily reused without having to manually animate it for every GMT file.

Currently, only hand patterns are supported by the addon. There is a lot of other pattern types that are unknown, but they can still be imported, modified, and exported. However, their usage is unknown so no info about them will be included in this article.

## Modifying patterns
In order to modify patterns, the armature you're animating needs to have a pattern bone. For older games, that bone is called `pattern_n`, and for newer games (Yakuza 0 and later) it is called `pattern_c_n`. You can find it in the root of GMD skeletons, in the same level as `center_c_n` and `vector_c_n` bones.

After selecting the pattern bone while in **Pose Mode**, you will be able to see the **GMT Pattern Properties** panel, if you go to the **Bone Properties** tab in the **Properties Editor** on the right.

<img src="https://user-images.githubusercontent.com/52977072/174453196-a992f9e9-19f5-49f8-98c5-a629379c49b9.png" alt="image" width="300"/>

From this panel, you can edit the pattern indices for the current frame for each hand. Opening the **[[GMT Pattern Indices | Modifying-Animation-Patterns#gmt-pattern-indices]]** sub-panel will display the indices of patterns that can be used with hands, as well as their names. You can use this list as a reference when modifying patterns.

![image](https://user-images.githubusercontent.com/52977072/174454793-6bbf6398-54f5-4121-93af-21dbd417feda.png)


## GMT Pattern Indices
Here is a list of pattern indices that can be used for animating patterns:

<img src="https://user-images.githubusercontent.com/52977072/174454365-f8c225a0-ec4a-46ec-889d-2b7d78a032d8.png" alt="image" width="300"/>

Each index has its name listed next to it. In the case of indices 14 to 17, these indices have a different name in Dragon Engine other than their name in Yakuza 0/Kiwami.

Pattern indices supported by each game (this list is incomplete):

- **Yakuza 3, 4**: 0 to 8.
- **Yakuza 5**: 0 to 13.
- **Yakuza 0/Kiwami**: 0 to 17.
- **Yakuza Kiwami 2**: 0 to 20.
- **Judgment**: 0 to 24.
- **Yakuza: Like a Dragon**: 0 to 25.
