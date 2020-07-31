# 2: Share price movements

## 2.1: Introduction

Most of the rules governing share price changes have so far been hardcoded. This will not entirely change, but the differences between games are usually not that dramatic that these cannot be handled by simple configuration clauses. This Wiki chapter will describe which rules currently can be tweaked by XML, obviating the need to write overriding methods in game-specific subclasses.

As yet, the only case that is configurable this way is the way how share prices move on  dividend payouts. Other cases may follow when applicable.

## 2.2: Dividend payout

Many games follow the simple 1830 rule that any payout will move the price token one square to the right. However, an increasing number of games follows different schemes. It turns out that a very simple configuration scheme can catch all cases in games that so far have attracted the interest of Rails developers.

The payout effects can be specified in `CompanyManager.xml` per train type within the `<TrainType>` tag as an inner tag  `<AdjustPriceOnPayout>`with the mandatory attribute `pricePerJump`. This attribute contains a list of percentages of the (old) share price that must be reached to cause a share price increase. The list has as many members as the number of different price jumps that the game allows. 

Examples:

    <AdjustPriceOnPayout pricePerJump="1"/>

This is the 1830-style common case, where any payout causes a one-square movement to the right (or up). This is the default and may therefore be omitted.
It says that the total payout must be larger than 1% of the share price to move one space. It works because revenues are always multiples of 10, and share prices above 990 do not occur.

    <AdjustPriceOnPayout pricePerJump="51,200,300,400"/>

This is the rather extreme case of 1825, where any payout must exceed half the share price, and where also double, triple and even quadruple jumps are allowed.

Other cases:

18EU:  `<AdjustPriceOnPayout pricePerJump="100"/>`

1860:  `<AdjustPriceOnPayout pricePerJump="100,100,200,200"/>` - the list is traversed from right to left, so only double and quadruple jumps come out

18Scan:  `<AdjustPriceOnPayout pricePerJump="100,200"/>`

SOH:  `<AdjustPriceOnPayout pricePerJump="101,201"/>` - share prices must be exceeded, not just reached

This scheme works for both linear and rectangular stock markets. It is unclear if it could be made to work for the hexagonal market of 1837. So far it has only been implemented for 18Scan, and SOH will follow. It is left to the developers if they want to use this scheme for other games. The default implementation in `OperatingRound.payout()` follows this scheme.
