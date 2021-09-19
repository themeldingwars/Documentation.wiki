These files are XML based and hold animation setting for a model. The file controls when sounds and effects are spawned or applied to the model.

These files reference *.anet files, which reference *.xmd files. [[XMD]] files are part of NaturalMotion's Morpheme tool and are a proprietary animation file. [[ANET]] and [[ANMD]] files appear to potentially be part of Morpheme as well.

An ANMD file may reference an ANET file in the following way:

```
anet_path="!Z:\Red5\Game\Factions\MOBs\Drones\A\A_EngineerDroneRig\Export\Morpheme\A_EngineerDrone_Utility_runtimeBinary\A_EngineerDrone_Utility.anet"
```