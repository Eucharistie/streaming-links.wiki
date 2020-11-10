# Social media links Schema

```txt
undefined#/properties/socialMedia
```

Links to social media accounts of this channel


| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                 |
| :------------------ | ---------- | -------------- | ------------ | :---------------- | --------------------- | ------------------- | -------------------------------------------------------------------------- |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [channel.schema.json\*](../out/channel.schema.json "open original schema") |

## socialMedia Type

`object` ([Social media links](channel-properties-social-media-links))

# Social media links Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                               |
| :-------------------- | -------- | -------- | -------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| [youtube](#youtube)   | Merged   | Optional | cannot be null | [Channel](channel-properties-social-media-links-properties-youtube-properties "undefined#/properties/socialMedia/properties/youtube") |
| [facebook](#facebook) | `object` | Optional | cannot be null | [Channel](channel-properties-social-media-links-properties-facebook "undefined#/properties/socialMedia/properties/facebook")          |
| [other](#other)       | `array`  | Optional | cannot be null | [Channel](channel-properties-social-media-links-properties-other "undefined#/properties/socialMedia/properties/other")                |

## youtube




`youtube`

-   is optional
-   Type: merged type ([Youtube properties](channel-properties-social-media-links-properties-youtube-properties))
-   cannot be null
-   defined in: [Channel](channel-properties-social-media-links-properties-youtube-properties "undefined#/properties/socialMedia/properties/youtube")

### youtube Type

merged type ([Youtube properties](channel-properties-social-media-links-properties-youtube-properties))

any of

-   [Youtube channel ID](channel-properties-social-media-links-properties-youtube-properties-anyof-youtube-channel-id "check type definition")
-   [Youtube url](channel-properties-social-media-links-properties-youtube-properties-anyof-youtube-url "check type definition")

## facebook




`facebook`

-   is optional
-   Type: `object` ([Details](channel-properties-social-media-links-properties-facebook))
-   cannot be null
-   defined in: [Channel](channel-properties-social-media-links-properties-facebook "undefined#/properties/socialMedia/properties/facebook")

### facebook Type

`object` ([Details](channel-properties-social-media-links-properties-facebook))

## other




`other`

-   is optional
-   Type: `string[]` ([Social media URL](channel-properties-social-media-links-properties-other-social-media-url))
-   cannot be null
-   defined in: [Channel](channel-properties-social-media-links-properties-other "undefined#/properties/socialMedia/properties/other")

### other Type

`string[]` ([Social media URL](channel-properties-social-media-links-properties-other-social-media-url))

### other Constraints

**unique items**: all items in this array must be unique. Duplicates are not allowed.
