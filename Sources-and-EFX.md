> Note: Punctuation lost during recovery from [wayback machine](https://web.archive.org/web/20151002050102/http://www.opentk.com:80/node/210), apologies for any errors.

#### Sources

Sources represent the parameters how a Buffer Object is played back. These parameters include the Source's Position, Velocity, Gain (Volume amplification) and more. The settings can be set/get by using AL.Source and AL.GetSource functions.

Continuation of the sourcecode from previous page:

```C#
uint[] MySources = new uint[2];
AL.GenSources(2, out MySources); // gen 2 Source Handles
 
AL.Source(TestSources(0, ALSourcei.Buffer, int(MyBuffers[0]) ; // attach the buffer to a source
 
AL.SourcePlay(MySources[0]); // start playback
AL.Source(MySources[0], ALSourceb.Looping, true); // source loops infinitely
 
AL.Source(MySources[1], ALSourcei.Buffer, int(MyBuffers[1]));
Vector3 Position = new Vector3(1f, 2f, 3f); 
AL.Source(MySources[1], ALSource3f.Position, ref Position);
AL.Source(MySources[1], ALSourcef.Gain, 0.85f);
AL.SourcePlay(MySources[1]);
 
Console.ReadLine(); // wait for keystroke before exiting
 
AL.SourceStop(MySources[0]); // halt playback
AL.SourceStop(MySources[1]) ;
 
AL.DeleteSources(2, ref MySources); // free Handles
// now delete Buffer Objects and dispose the AudioContext
```

#### EFX
I'm sorry to do this, but if you want to work with EFX there is no other way. All I can give here is a brief overview that might help you make the decision if EFX is what you need. You will have to download the OpenAL SDK to get a copy of "Effects Extension Guide.pdf" from Creative labs, for in-depth information about programming with DSPs.

My advice is ignoring EFX, unless your game project is in 1st Person 3D. Environmental effects might look nice as a "selling point" on paper, but do not add any gameplay value to a Strategy game, or a 2D platform game.

The addition to OpenAL with EFX Extension is the rerouting of output signals.

* In vanilla OpenAL you load a Buffer, attach it to a Source and besides the Source's parameters that's all the influence you have about what ends up in the mixer.
* With EFX you may reroute a source's output through Filters and/or into Auxiliary Effect Slots. This allows more fine control about how a Source sounds when played, which is useful to achieve the effect of obstruction, occlusion or exclusion of a sound due to environment features like walls, obstacles or doors.

The new OpenAL Objects that come with EFX are "Effect", "Auxiliary Effect Slot" and "Filter".

An **Effect Object** stores the type of effect and the values for parameters of that effect. Types of Effects are for example Echo, Distortion, Chorus, Flanger, etc.

**Auxiliary Effect Slots** are containers for Effect Objects, whose output goes directly into the final output mix. The Slots are only used if there is a valid Effect Object attached to them, binding the reserved Handle 0 to a Slot will detach the previously bound Effect Object from it.

A Filter can be attached to a source, and either filter the "dry signal" that goes directly into the output mixer, or filter the "wet signal" that is forwarded to an Auxiliary Effect Slot.
