# 2: Certificates and shares

by Erik Vos

Last update 2021/02/20

## 2.1: Terminology

_In Rails, there is no such thing as a share object._

18xx games generally make a sharp distinction between shares and certificates. From the early days on, Rails has attempted to strictly follow that distinction, although in practice it has not always happened. Occasionally I am renaming variables and methods to move towards that goal.

In short: _certificates_ are objects, words containing _share_ refer to administrative numbers.   


The intended terminology is as follows:

**Certificate**: a Java object that represents a card in the physical board game. Each such card represents a certain percentage of ownership (a _share_) of a company. In practice, that percentage varies between 5% and 100%.

**Certificates**: a collection of such objects, together representing a certain percentage of ownership.

**Certificate size**: the number of _share units_ (or _shares_ for short) represented by one certificate.

**Share unit**: a number representing the smallest certificate size of one company. Again, share units vary from 5% to 100%.

**Share**: a number representing a certain percentage of ownership of a company, usually the total size of a set of certificates.

**Shares**: the number of _share units_ contained in a _share_ (i.e. one or more certificates).


## 2.2: Basics

The certificates of companies are defined in `CompanyManager.xml` by one or more `<Certificate>` tags within either `<Company>` or `<CompanyType>` tags. Certificates defined for a company type are applied to all companies of that type, and cannot be redefined for such companies, as all Certificate specifications add up.

### 2.2.1: Attributes

    Attribute name   Values        Mandatory?   Remarks
    --------------------------------------------------------------------------------------------
    type             "President"   see note 1   
    shares           number           yes       usually 1 or 2; other values are rare.
    number           number           yes       the number of certificates of that specification.
    available        "yes"/"no"       no        cert-level availability, see note 2

Notes:
1. The only allowed value is `"President"`. This attribute is mandatory for the first certificate, and forbidden for all others.

2. This attribute is also called "certificate-level availability" and should not be confused with the "company-level availability", which is defined per company (see chapter 2.3 below). The default value is `yes` or `true`, in which case this attribute is usually omitted. The value `no` or `false` means that the certificate(s) are never directly buyable, but will be exchanged at some point for another certificate. (Perhaps `reserved` would have been a better attribute name; it once existed but was not parsed and used).

### 2.2.2: Numbering

Each certificate in a game gets a unique identifier, which can sometimes be found in log files. 

Certificate ids have the format `comp_seqno` where `comp` is the company id (usually an abbreviation of the company name), and `seqno` a sequence number starting at 0. The president's certificate always has sequence number 0.

## 2.3: Company and Certificate availability

Both the `<Company>` and `<Certificate>` tags can have the attribute `available="no"`, but the meaning of these attributes is different.

Availability on _company level_ defines into which Bank portfolio (either `unavailable` or `ipo`) all _buyable_ certificates will be inserted at the game start: if "yes" then in `ipo`, otherwise in `unavailable`. In the latter case, the buyable certificates of a company must at some point in the game be transferred to `ipo`, which process is preferrably to be configured by `<ReleaseRule>` tags (see chapter 2.4). Only certificates in `ipo` (and, of course, `pool` and in some games a company `treasury`) can be bought in Stock Rounds.  

Availability on _certificate level_ defines in which Bank portfolio the certificates will end up once company certificates become buyable. If "yes", in the `ipo`, else these stay in `unavailable`.

In a table:

    Comp-level   Cert-level   At game start   When buyable
    ------------------------------------------------------
       yes          yes           ipo             ipo
       no           yes        unavailable        ipo
       yes          no         unavailable    unavailable
       no           no         unavailable    unavailable


## 2.4: Company and certificate releases

The term "release" is used here to describe the process of making initially unavailable company certificates buyable in stock rounds (if the word 'release' is considered ambiguous, I'm open to better suggestions). This is done by moving certificate objects from the `unavailable` to the `ipo` Bank portfolio. 

Where applicable, `CompanyManager.xml` can now contain any number of `<ReleaseRule>` tags withing the `<CompanyManager>` tag. For each rule, an instance is created of the new **ReleaseRule** class, which does the checking and releasing.

**Attributes**:

    Attribute     Mandatory?    Values                                   See note
    -------------------------------------------------------------------------------
    sold             yes        comma-separated list of sold conditions      1
    released         yes        comma-separated list of company names        2

Notes:

1. A sold condition has the format `company:percentage`, of which company is the (abbreviated) name, and `percentage` is the share (remember: percentage of ownership) that must have  been sold from the IPO.  This part is optional, absence means that no certificate of that company may be left in the IPO. (The percentage as defined here only works for companies that start with 100% shares in the IPO. If other cases surface, the sold check must be refined). The whole sold list may also consist of the single word `"StartPacket"`, in which case the start packet is checked for being complately sold.

2. From each company in the released list, alle certificates _not_ marked unavailable are moved to the IPO.

Examples:

- In 1835: `<ReleaseRule sold="BA:20" released="PR"/>` releases the 40% buyable Prussian certificates as soon as the Badische has started by buying its 20% presidency.

- in 1837v1: `<ReleaseRule sold="StartPacket" released="K1,K2,K3"/>` releases the KK minors as soon as the start packet is completely sold. (I'm not sure if specifying this rule is really inevitable in this case; it so happened that the KK minors were marked unavailable.) 

- in 1837v2: `<ReleaseRule sold="U1,U3" released="BH,BK,CL,GT,MS,SB,TH,KK,Sd,Ug"/>` releases the buyable certificates of all major companies. The sold rule here refers to the second shares of these Ug minors, which are sold in a stock round.

The rules are checked in the sequence in which these are specified, and only the first unfulfilled rule is checked at each point in time. So the ordering of these rules is critically important.

This new feature has been applied to 1835 and 1837; I will look at 1825 later.


## 2.5: Share prices

## 2.6: Share price movements

### 2.6.1: Introduction

Most of the rules governing share price changes have so far been hardcoded. This will not entirely change, but the differences between games are usually not that dramatic that these cannot be handled by simple configuration clauses. This Wiki chapter will describe which rules currently can be tweaked by XML, obviating the need to write overriding methods in game-specific subclasses.

As yet, the only case that is configurable this way is the way how share prices move on  dividend payouts. Other cases may follow when applicable.

### 2.6.2: Dividend payout

Many games follow the simple 1830 rule that any payout will move the price token one square to the right. However, an increasing number of games follows different schemes. It turns out that a very simple configuration scheme can catch all cases in games that so far have attracted the interest of Rails developers.

The payout effects can be specified in `CompanyManager.xml` per train type within the `<TrainType>` tag as an inner tag  `<AdjustPriceOnPayout>`with the mandatory attribute `pricePerJump`. This attribute contains a list of percentages of the (old) share price that must be reached to cause a share price increase. The list has as many members as the largest price jump that the game allows. 

Examples:

    <AdjustPriceOnPayout pricePerJump="1"/>

This is the 1830-style common case, where any payout causes a one-square movement to the right (or up). This is the default and may therefore be omitted.
It says that the total payout must at least 1% of the share price to move one space. It works because revenue amounts are always a multiple of 10, and share prices above 990 do not occur.

    <AdjustPriceOnPayout pricePerJump="51,200,300,400"/>

This is the rather extreme case of 1825, where any payout must exceed half the share price, and where also double, triple and even quadruple jumps are allowed.

Other cases:

18EU:  `<AdjustPriceOnPayout pricePerJump="100"/>`

1860:  `<AdjustPriceOnPayout pricePerJump="100,100,200,200"/>` - the list is traversed from right to left, so only double and quadruple jumps come out

18Scan:  `<AdjustPriceOnPayout pricePerJump="100,200"/>`

SOH:  `<AdjustPriceOnPayout pricePerJump="101,201"/>` - share prices must be exceeded, not just reached

This scheme works for both linear and rectangular stock markets. It is unclear if it could be made to work for the hexagonal market of 1837. So far it has only been implemented for 18Scan and SOH. Others may follow. It is left to the developers if they want to use this scheme for other games. The default implementation in `OperatingRound.payout()` follows this scheme.
