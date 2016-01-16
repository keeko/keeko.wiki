Keeko comes with a lot of statistical data. That is:

- Languages (+ Type and Scope)
- Countries and Subdivisions
- Currencies
- Territories

They contain a lot of specified data, such as ISO or UN standards.

## Languages

Languages are standardized in [ISO 639](http://www.iso.org/iso/home/standards/language_codes.htm) which comes in 5 parts. These parts are stored with each language:

- ISO 639-1: two-letter codes, one per language or ISO 639 macrolanguage.
- ISO 639-2/T (Terminology): three-letter codes, for the same languages as 639-1.
- ISO 639-2/B (Bibliographic): three-letter codes, mostly the same as 639-2/T, but with some codes derived from English names rather than native names of languages.
- ISO 639-3: three-letter codes, the same as 639-2/T for languages, but with distinct codes for each variety of an ISO 639 macrolanguage.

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



## Countries and Subdivisions

## Currencies

## Territories
