# 3. Stop properties

## 3.1. Introduction

_Stop properties_ are about the interaction between trains and stations: if they are allowed to run to and through a station, how they score there and (indirectly) what revenue they gain. These properties are contained in a Java class called Access, and that also is the tag name where these properties, if non-default, are specified. 

The values of these properties are static, these do not change during a game. The effect of tokens laid on city stations is therefore not included.

## 3.2 Properties

The stop properties include:

* **runTo**: if trains may run _to_ or _from_ a station as the start- or endpoint of a route. Possible values are: `"yes"`, `"no"`, `"tokenonly"` and `"trains:xxxx"`.
The value `"tokenonly"` means that access is only granted to a company that has laid a token in that hex (as with the 18Scan offmap cities).
A special value is `"trains:xxxx"` (no spaces), where "xxxx" must indicate one or more train _categories_ (passenger, goods) that are allowed to run to a station. `"passenger"` is the default and can be omitted if a game has only one train category, as is usually the case. Other names (such as `"goods"`) are not predefined and free to choose. Multiple values after the colon are allowed and should be separated by commas.

* **runThrough**: if trains may run _through_ a station (if not fully tokened). Possible values are: `"yes"`, `"no"`, `"tokenonly"` and `"always"`.
Again, `"tokenonly"` means that access is only granted to a company that has laid a token in that hex. This applies to the PRR home station in 1830. `"always"` allows running through a station even if it is fully tokened.

* **mutexId**: an arbitrary string that can be used to mark certain stations of which only one may be included in a train route. For instance, in 1837, goods trains may only access one mine. This can be achieved to mark all mines with `mutexId="Mine"` (or any other string). 
This property replaces the former property **loop**, which only restricted running to two stations on the same hex or off-map area. 
The existing hex property **city** still performs that same function, mainly used for off-map  areas and cities like Berlin in 1835.

* **score**: the value can be `"major"`, `"minor"` or `"no"`. Only needed for "+" trains, to count their stops appropriately. `"major"` applies to stops counting towards the number before the "+", and `"minor"` similarly to the count after the "+".

## 3.3. Specification levels

## 3.4. Configuration details 