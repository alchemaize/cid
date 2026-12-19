# Financial services rule pack: opt-in

Ask the user during Requirements Validation:

> Does this system handle payment card data, feed financial reporting, or fall under a SOC 2 audit? If yes, CID can apply the financial services rule pack, aligned to PCI DSS v4.0, SOX Section 404 change and segregation-of-duties controls, and SOC 2 trust services criteria. It records evidence for your auditor and doesn't certify the system. Which apply? (none / PCI DSS / SOX / SOC 2, any combination)

If any apply, load `financial-services-compliance.md` from this folder and apply the selected scopes.
