# 3. Stop properties

## 3.1. Introduction

_Stop properties_ are about the interaction between trains and stations: if they are allowed to run to and through a station, how they score there and (indirectly) what revenue they gain there. These properties are contained in a Java class called Access, and that also is the tag name where these properties, if non-default, are specified. 

The values of these properties are static, these do not change during a game. The effect of tokens laid on city stations is therefore not included.

## 3.2 Properties

The stop properties include:

* **runTo**: if trains may run _to_ or _from_ a station as the start- or endpoint of a route. A special value is `"trains:xxxx"`, in which case only certain train _categories_ (passenger, goods) are allowed to run to a station (`"passenger"` is the default and can be omitted).

* **runThrough**: if trains may run _through_ a station (if not fully tokened). 

* **mutexId**: an arbitrary string that can be used to mark certain stations of which only one may be included in a train route. For instance, in 1837, goods trains may only access one mine. This can be achieved to mark all mines with `mutexId="Mine"`. 
This property replaces the former property **loop**, which only restricted running to two stations on the same hex or off-map area. 
The existing hex property **city** still performs that same function, mainly used for off-map multi-hex areas and cities as Berlin in 1835.

* **score**: the value can be either `"major"` or `"minor"`. Only needed to make "+" trains count their stops appropriately.