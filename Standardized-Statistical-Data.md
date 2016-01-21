Keeko comes with a lot of standardized statistical data. That is:

- [Languages](#languages)
  - [Language Types](#language-type)
  - [Language Scopes](#language-scope)
  - [Language Scripts](#language-script)
  - [Language Variants](#language-variants)
  - [Language Families and Groups](#language-families-and-groups)
- [Currencies](#currencis)
- [Continents](#continents)
- [Countries](#countries)
- [Subdivisions](#subdivisions)

## Notes

Some notes that help you understand the following data:

- Unless differently stated, names are in english. Examples for different names: *formal_native_name*  or *short_native_name*
- Most Model strongly relate to a specified standard (most of the time an ISO standard). This standard is clearly documented below. Most columns relate to that standard (which means they aren't prefix with the related standard).

## Dataset

- The dataset is created from publicy available sources (Most of the time, there is a reference for the datasource given on each entry below)
- That said, the dataset is *as is*, it's highly likely to be incomplete and inaccurate, yet huge

### Status
- Language to Family mapping: This has been done lately by using wikipedia as datasource, which only lists 358 languages with their families, yet the database contains almost 8000 language entries
- Country: Postal Code Format and Regex is incomplete

## Languages

<table>
<tr><th>Standard</th><td>ISO 639</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\Language</code></td></tr>
</table>

Languages are standardized in [ISO 639](http://www.iso.org/iso/home/standards/language_codes.htm) which comes in 5 parts. These parts are stored with each language:

- ISO 639-1: two-letter codes, one per language or ISO 639 macrolanguage.
- ISO 639-2/T (Terminology): three-letter codes, for the same languages as 639-1.
- ISO 639-2/B (Bibliographic): three-letter codes, mostly the same as 639-2/T, but with some codes derived from English names rather than native names of languages.
- ISO 639-3: three-letter codes, the same as 639-2/T for languages, but with distinct codes for each variety of an ISO 639 macrolanguage.
- Parent macrolanguage or collection (if present)
- Prefix: A language subtag which is highly required to use along with the language for locales. If a prefix is given this mostly means the language is an extended language (extlang)
- Assigned type, scope and family (see below)
- Default Script (if present, see below)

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

Datasources:
- [SIL](http://www-01.sil.org/iso639-3/download.asp)
- [IANA language subtag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

### Language Scope

<table>
<tr><th>Standard</th><td>ISO 639-3</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\LanguageScope</code></td></tr>
</table>

Every language correspondents to some range of variation in linguistic expression. The range of varieties that are denoted can have different scopes:

- Individual language
- Macrolanguages
- Collections of languages
- Dialects
- Reserved for local use
- Special situations

References:
- [SIL: Scope of denotation for language identifiers](http://www-01.sil.org/iso639-3/scope.asp)

Datasources:
- [IANA language subtag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

### Language Type

<table>
<tr><th>Standard</th><td>ISO 639-3</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\LanguageType</code></td></tr>
</table>

Languages defined in ISO 639-3 are identified to be one of the following five types:

- Living languages
- Extinct languages
- Ancient languages
- Historic languages
- Constructed languages

References:
- [SIL: Types of individual languages](http://www-01.sil.org/iso639-3/types.asp)

Datasources:
- [IANA language subtag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry)

### Language Script

<table>
<tr><th>Standard</th><td>ISO 15924</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\LanguageScript</code></td></tr>
</table>

[ISO 15924](https://www.wikiwand.com/en/ISO_15924), Codes for the representation of names of scripts, defines codes for a number of writing systems (scripts). Scripts come with:

- Alpha-4: The ISO 639-2 oriented 4-letter code, e.g. *Latn* for Latin script
- Numeric: A numerical representation of the code
- Name: The name of the script
- Alias: An alias for some scripts
- Direction: Either `ltr` or `rtl`

### Language Variants

<table>
<tr><th>Standard</th><td>???</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\LanguageVariant</code></td></tr>
</table>

Languages can come in different variants. 

### Language Families and Groups

<table>
<tr><th>Standard</th><td>ISO 639-5</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\LanguageFamily</code></td></tr>
</table>

As standardized in [ISO 639-5](https://www.wikiwand.com/en/List_of_ISO_639-5_codes) contains language families and groups.

References:
- [Official list of ISO 639-5 codes](http://www.loc.gov:8081/standards/iso639-5/id.php)

## Currencies

<table>
<tr><th>Standard</th><td>ISO 4217</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\Currency</code></td></tr>
</table>

Currencies are standardized in [ISO 4217](https://www.wikiwand.com/en/ISO_4217). These values are stored along with each currency:

- alpha3: The ISO 4217 code
- numeric: An ISO 4217 numeric code
- name: A currency name
- decimal digits: how much decimal digits a currency has
- A sub divisor
- symbol and sub symbol left and right

## Continents

<table>
<tr><th>Standard</th><td>UN M.49</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\Continent</code></td></tr>
</table>

Continents are a composition of macro geographical regions and their respective geographical sub-regions as standardized in [UN M.49](http://unstats.un.org/unsd/methods/m49/m49.htm) by the United Nations Statistics Division.

References & Datasources:
- [Composition of macro geographical (continental) regions, geographical sub-regions, and selected economic and other groupings ](http://unstats.un.org/unsd/methods/m49/m49regin.htm)

## Countries

<table>
<tr><th>Standard</th><td>ISO 3166-1</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\Country</code></td></tr>
</table>

Country codes are standarized in [ISO 3166](http://www.iso.org/iso/home/standards/country_codes.htm) which comes in three parts. ISO 3166-1 is used for (active) countries and is the main reference. These information are available:

- [ISO 3166-1 alpha-2](https://www.wikiwand.com/en/ISO_3166-1_alpha-2): two-letter country codes which are the most widely used of the three.
- [ISO 3166-1 alpha-3](https://www.wikiwand.com/en/ISO_3166-1_alpha-3): three-letter country codes which allow a better visual association between the codes and the country names than the alpha-2 codes.
- [ISO 3166-1 numeric](https://www.wikiwand.com/en/ISO_3166-1_numeric): three-digit country codes which are identical to those developed and maintained by the United Nations Statistics Division, with the advantage of script (writing system) independence, and hence useful for people or systems using non-Latin scripts.
- [IOC Country code](https://www.wikiwand.com/en/List_of_IOC_country_codes): The country code by the International Olympic Committee as used at sport events
- [IANA Top-Level-Domain](https://www.iana.org/domains/root/db): Mostly based on ISO 3166-1 alpha-2 with some exceptions (e.g. `.uk` instead of `.gb` for great britain)
- ITU-T country calling code
- Capital of the country
- Formal Name: e.g. *Federal Republic of Germany*
- Formal Name (in local language): e.g. *Bundesrepublik Deutschland*
- Short Name: e.g. *Germany*
- Short Name (in local language): e.g. *Deutschland*
- Assigned [Continent](#continents)
- Assigned [Currency](#currencies)
- [Country Type](#country-type) and a possible Country SubType.
- Sovereignity, depending on the type.
- Postal Code Format
- Postal Code Regex
- Some countries also have a bounding box, which can be used to locate the country on a map (e.g. Google Maps).

References:
- [Wikipedia ISO 3166](https://www.wikiwand.com/en/ISO_3166)
- [Wikipedia ISO 3166-1](https://www.wikiwand.com/en/ISO_3166-1)
- [Wikipedia Dependent Territories](https://www.wikiwand.com/en/Dependent_territory)
- [ITU-T E.123](https://www.itu.int/itu-t/recommendations/rec.aspx?rec=5341)
- [ITU-T E.164](https://www.itu.int/itu-t/recommendations/rec.aspx?rec=10688)

Datasources:
- [GeoNames](http://www.geonames.org/export/)
- [Open Geocode](http://www.opengeocode.org/download.php)
- [datahub](https://datahub.io/dataset/iso-3166-1-alpha-2-country-codes/resource/9c3b30dd-f5f3-4bbe-a3cb-d7b2c21d66ce?inner_span=True)

### Country Type

The country type says what kind of country that is. For the majority of countries it is *Independent State*, however some of them are a *Dependency* to some other country, which is their sovereignity. A Sub-Type gives a further specification.

## Subdivisions

<table>
<tr><th>Standard</th><td>ISO 3166-2</td></tr>
<tr><th>PHP Class</th><td><code>keeko\core\model\Subdivision</code></td></tr>
</table>

In [ISO-3166-2](https://www.wikiwand.com/en/ISO_3166-2) subdivisions are standardized. They are a compound of the country alpha-2 letter code + the subdivison code with can be alphabetic, numeric or alphanumeric. Subdivions are assigned a subdivions type which is the administrative role for the respective country.

### Subdivision Type

A subdivision type is an administrative role within the respective country. Subdivions are assigned one subdivions type.

# Resources
Some more global resources:

- [OCLA](http://www.language-archives.org)
- [Ethnologue](https://www.ethnologue.com/)
- [Glottolog](http://glottolog.org)