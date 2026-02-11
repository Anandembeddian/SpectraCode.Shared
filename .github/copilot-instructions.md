# SpectraCode.Shared - Copilot Instructions

## PURPOSE

Shared libraries consumed by all SpectraCode products.

## RULES

- No product-specific logic
- No UI dependencies
- No framework dependencies beyond .NET 8 BCL
- Prefer fixed-width AUTOSAR types (uint8, sint16, float32, etc.)
- Follow MISRA-C naming conventions for type mappings
