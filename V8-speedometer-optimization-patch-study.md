# Patch lists: 
<br>

| Patch Number | Patch Name | Patch Comment  Patch URL | Optimizing Patch? |
| ------| ------ | ------------ | ------ |
| #44957 | [ic] Handle JSArray::length in CodeStubAssembler::CallGetterIfAccessor. | When accessing JSArray::length property from GenericPropertyLoad (i.e. via a megamorphic KEYED_LOAD_IC), we'd always go to the runtime at this point, because the CallGetterIfAccessor method didn't support AccessorInfos at all. Now there's initial support for JSArray::length, which reduces the number of %KeyedGetProperty calls we see in the Speedometer/EmberJS test by 5000. <br> https://codereview.chromium.org/2842373005 | Yes |
| #43598 | [RuntimeCallStats] Exclude Adwords and Speedometer from Total calculation. | Adwords dominates the numbers and is flaky. Speedometer is measured elsewhere. <br> Perf sheriffs: This will change the numbers on the RuntimeStats benchmarks.<br> https://chromium-review.googlesource.com/449674 | No |
| #42955 | Ignore generic IC state count for Ignition->Turbo tier up decision. | We benefit from the optimizing compiler even if the IC state is generic, so we'd better ignore the generic IC state count for the optimization decision. This improves our speedometer score from 61.5 to 63.7 (default configuration is 65.9). <br> https://codereview.chromium.org/2674203002 | Yes |
| #42323 | [turbofan] Add support for (deferred) instance migration. | Fix a deoptimization loop in TurboFan, where we'd constantly fail the same map check due to not trying instance migration, when there are migration targets in the map check list. This deoptimization loop showed up on the React test in Speedometer. <br> https://codereview.chromium.org/2621423006 | Yes |
| #41324 | Revert of [turbofan] Utilize String comparison feedback.<br>(patchset #1 id:1 of https://codereview.chromium.org/2523463002/ ) | Reason for revert: Seems to regress speedometer on Ignition and doesn't cause any improvements elsewhere. <br> https://codereview.chromium.org/2531183003 | Yes |
| #37827 | [builtins] Object.prototype.toString() as TurboFan stub. | For angular.js on Speedometer, this results in 8.96% speed up, i.e., the tests take on average 762ms with this patch, 837ms without. <br> https://codereview.chromium.org/2134803002 | Yes |
| #35468 | Replace DefineIndexedProperty with %CreateDataProperty. | This should bring back the performance of speedometer-backbone at least very close to the performance before @@species. <br> https://codereview.chromium.org/1879053003 | Yes |
| #32599 | Revert of Provide call counts for constructor calls, surface them as a vector IC. <br> (patchset #4 id:60001 of https://codereview.chromium.org/1476413003/ ) | Reason for revert: <br> Seems to be (mostly) responsible for the most recent Speedometer regression, not 100% sure. Let's see what the bots have to say. <br> https://codereview.chromium.org/1489413006 | Yes |
| #31086 | [runtime] Share constructor/non-constructor bound function maps. | Properly share both the constructor and the non-constructor maps for bound functions. Previously we had only the non-constructor map shared on the native context, and we had to create a new map for every bound function whose \[\[BoundTargetFunction\]\] is a constructor (in the ES6 sense). <br> This should repair the most recent regression on Speedometer. <br> https://codereview.chromium.org/1379323002 | Yes |
| #26405 | Reset inlining limits due to overly long compilation times in Speedometer, Dart2JS | <br> https://codereview.chromium.org/900553003 | Yes |
<br>

# Details: 
<br>

| #44957  [ic] Handle JSArray::length in CodeStubAssembler::CallGetterIfAccessor. |
| ------------ |

```cpp
The Call path is:
KeyedLoadICGeneric --> GenericPropertyLoad  ---> CallGetterIfAccessor

The original CallGetterIfAccessor method only supported AccessorPair case, this patch added AccessorInfo case which 
can return JSArray::length property in builtin function directly and doesn't need to call runtime function.

```
<br>

| #43598 [RuntimeCallStats] Exclude Adwords and Speedometer from Total calculation. |
| ------------ |

```cpp
Not an optimization patch.
```
<br>

| #42955 Ignore generic IC state count for Ignition->Turbo tier up decision. |
| ------------ |

```cpp
Although optimized code with many generic ICs are slowly,  It still faster than Ignition code.

This patch ignored the generic IC state count for optimization decision. So Ignition code will be optimized earlier than
before.

```
<br>

| #42323 [turbofan] Add support for (deferred) instance migration. |
| ------------ |

```cpp
Original TF code will fall into deoptimization loop if there are migration targets in the map check list.
The reason is:
same map check will constantly fail due to not trying instance migration when map check fail.

This patch Added trying instance migration case support when building TF graph for CheckMaps.

For trying instance migration case, When map check failed, TF will call TryMigrateInstance runtime and check the map again
instead of deoptimizing immediately.

```

<br>

| #41324 Revert of [turbofan] Utilize String comparison feedback. |
| ------------ |

```cpp
Original Intention is:
Make use of the existing String feedback to optimize compare operations in TurboFan.

It seems to regress speedometer on Ignition and doesn't cause any improvements elsewhere. So revert it.

```

<br>

| #37827 [builtins] Object.prototype.toString() as TurboFan stub. |
| ------------ |

```cpp
Original ObjectProtoToString builtin is C++ function.
This patch is: 
Speedup ObjectProtoToString builtin with TurboFan codestub which is near Assembly code and faster than C++ function.

The reason from Google is:
It's actually one of the top used builtins, and fairly straightforward to make faster.

```
<br>

| #35468 Replace DefineIndexedProperty with %CreateDataProperty. |
| ------------ |

```cpp
This one of the patches for recover 16.6% regression in blink_perf.css at 382304:382307 bug 
(https://bugs.chromium.org/p/chromium/issues/detail?id=596825 )

This patch is:
Replace slow Javascript runtime DefineIndexedProperty with faster C++ runtime %CreateDataProperty.

```
<br>

| #32599 Revert of Provide call counts for constructor calls, surface them as a vector IC. |
| ------------ |

```cpp
Original patch:
Provide call counts for constructor calls, surface them as a vector IC.

This patch is:
Added ConstructICStub case alongside CallIC in ICs related code.

But It seems to be (mostly) responsible for the most recent Speedometer regression, not 100% sure. So revert it.

```

<br>

| #31086 [runtime] Share constructor/non-constructor bound function maps. |
| ------------ |

```cpp
This patch is:
When creating Special map for non-constructor bound functions, It also copy the map and set it to constructor bound
functions.
So we needn't create a new map for every bound function whose [[BoundTargetFunction]] is a constructor (in the ES6 sense).

```

<br>

| #26405 Reset inlining limits due to overly long compilation times in Speedometer, Dart2JS. |
| ------------ |

```cpp
This patch is:
Reduce inlining limits due to overly long compilation times in Speedometer, Dart2JS. It also added always inlining of 
small methods, which slightly mitigates the performance loss on raytrace.

This patch was only for Crankshaft.
```

<br>

# What we learned: 
<br>

|  |  |
| ------| ------ |
|1.| Try to optimize the Javascript function as soon as possible.|
|2.| Top used builtins and runtime function should be converted to TurboFan codestub if possible.|
|3.| Handle more special cases in Jitted code and try not to call the runtime if possible.|