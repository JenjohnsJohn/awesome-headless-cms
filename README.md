# awesome-headless-cms

Headless CMS resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [docs.strapi.io](https://docs.strapi.io/)
- [payloadcms.com/docs](https://payloadcms.com/docs)
- [directus.io/docs](https://directus.io/docs)
- [www.sanity.io/docs](https://www.sanity.io/docs)

## Practical comparison

Model a bilingual article and keep the draft separate from public content. Remove a translated field to test fallback.

Compare editorial preview, schema migration and export options across two systems.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
