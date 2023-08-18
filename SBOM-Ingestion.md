To uncover potential compliance issues in your Open Source project now you will be able to attach an SBOM file including the list of components you don’t want to see in the audit results.

## Supported Format

- CycloneXD
- SPDX
- Custom JSON Format: see example
```
{
    "components": [
        {
            "purl": "pkg:npm/firetool"
        },
        {
            "purl": "pkg:github/francostramana/firetools"
        }
    ]
}
```