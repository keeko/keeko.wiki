Keeko comes with a lot of standardized statistical data. That is:

- [Languages](#languages)
- [Currencies](#currencis)
- [Territories](#territories)
- [Countries](#countries)
- [Subdivisions](#subdivisions)

## Languages

Languages are standardized in [ISO 639](http://www.iso.org/iso/home/standards/language_codes.htm) which comes in 5 parts. These parts are stored with each language:

- ISO 639-1: two-letter codes, one per language or ISO 639 macrolanguage.
- ISO 639-2/T (Terminology): three-letter codes, for the same languages as 639-1.
- ISO 639-2/B (Bibliographic): three-letter codes, mostly the same as 639-2/T, but with some codes derived from English names rather than native names of languages.
- ISO 639-3: three-letter codes, the same as 639-2/T for languages, but with distinct codes for each variety of an ISO 639 macrolanguage.
- Parent macrolanguage (if present)
- Assigned type and scope (see below)
- Default Script (if present, see below)
- 

and have a scope and type assigned.

API & Example:

```php
$german = LanguageQuery::create()->filterByAlpha2('de')->findOne();
echo $german->getAlpha2(); // de
echo $german->getAlpha3T(); // deu
echo $german->getAlpha3B(); // ger
echo $german->getAlpha3(); // deu
```

References:

- [Wikipedia: ISO 639](https://www.wikiwand.com/en/ISO_639)
- [ISO 639-3 Code Table](http://www-01.sil.org/iso639-3/codes.asp)

### Language Scope

### Language Script

[ISO 15924](https://www.wikiwand.com/en/ISO_15924), Codes for the representation of names of scripts, defines codes for a number of writing systems (scripts). Scripts come with:

- Code: The ISO 639-2 oriented 4-letter code, e.g. *Latn* for Latin script
- No: A numerical representation of the code
- Name: The name of the script
- Alias: An alias for some scripts
- Direction: Either `ltor` or `rtol`

API:

```php
// class: keeko\core\model\LanguageScript
```

### Language Families and Groups

As standardized in [ISO 639-5](https://www.wikiwand.com/en/List_of_ISO_639-5_codes) contains language families and groups.

API:

```php
//class: keeko\core\model\LanguageFamily
```

References:
- [Official list of ISO 639-5 codes](http://www.loc.gov:8081/standards/iso639-5/id.php)

## Currencies

ISO-4217

## Territories

Territories are a composition of macro geographical (contintental) regions and their respective geographical sub-regions as standardized in the [UN M.49](http://unstats.un.org/unsd/methods/m49/m49.htm) by the United Nations Statistics Division.

API:

```php

```

References:
- [Composition of macro geographical (continental) regions, geographical sub-regions, and selected economic and other groupings ](http://unstats.un.org/unsd/methods/m49/m49regin.htm)

## Countries
Country codes are standarized in [ISO 3166](http://www.iso.org/iso/home/standards/country_codes.htm) which comes in three parts. ISO 3166-1 is used for (active) countries and is the main reference. These information are available:

- [ISO 3166-1 alpha-2](https://www.wikiwand.com/en/ISO_3166-1_alpha-2): two-letter country codes which are the most widely used of the three.
- [ISO 3166-1 alpha-3](https://www.wikiwand.com/en/ISO_3166-1_alpha-3): three-letter country codes which allow a better visual association between the codes and the country names than the alpha-2 codes.
- [ISO 3166-1 numeric](https://www.wikiwand.com/en/ISO_3166-1_numeric): three-digit country codes which are identical to those developed and maintained by the United Nations Statistics Division, with the advantage of script (writing system) independence, and hence useful for people or systems using non-Latin scripts.
- [IOC Country code](https://www.wikiwand.com/en/List_of_IOC_country_codes): The country code by the International Olympic Committee as used at sport events
- [IANA Top-Level-Domain](https://www.iana.org/domains/root/db): Mostly based on ISO 3166-1 alpha-2 with some exceptions (e.g. `.uk` instead of `.gb` for great britain)
- ITU-T country calling code
- Capital of the country
- Formal Name (in english): e.g. *Federal Republic of Germany*
- Formal Name (in local language): e.g. *Bundesrepublik Deutschland*
- Short Name (in english): e.g. *Germany*
- Short Name (in local language): e.g. *Deutschland*
- Assigned [Territory](#territories)
- Assigned [Currency](#currencies)
- Some countries also have a bounding box, which can be used to locate the country on a map (e.g. Google Maps).

References:
- [Wikipedia ISO 3166](https://www.wikiwand.com/en/ISO_3166)
- [Wikipedia ISO 3166-1](https://www.wikiwand.com/en/ISO_3166-1)
- [ITU-T E.123](https://www.itu.int/itu-t/recommendations/rec.aspx?rec=5341)
- [ITU-T E.164](https://www.itu.int/itu-t/recommendations/rec.aspx?rec=10688)

## Subdivisions

ISO-3166-2