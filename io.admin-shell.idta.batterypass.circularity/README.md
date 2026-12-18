# Scope

This namespace is reserved for the Submodel Template Specification (SMT) IDTA-02035-7 Digital Battery Passport - Part 7: Circularity


Namespace: urn:samm:io.admin-shell.idta.batterypass.circularity


The battery passport consists of the following 7 parts:

*	Digital Battery Passport - Part 1: Digital Nameplate (IDTA-02035-1)
*	Digital Battery Passport - Part 2: Handover Documentation (IDTA-02035-2)
*	Digital Battery Passport - Part 3: Product Carbon Footprint  (IDTA-02035-3)
*	Digital Battery Passport - Part 4: Technical Data (IDTA-02035-4) 
*	Digital Battery Passport - Part 5: Product Condition  (IDTA-02035-5)
*	Digital Battery Passport - Part 6: Material Composition  (IDTA-02035-6)
*	Digital Battery Passport - Part 7: Circularity  (IDTA-02035-7)

Source GitHub IDTA for .aasx file and Submodel Template Specification etc.: https://github.com/admin-shell-io/submodel-templates 

# General

The folder "gen" for each version contains sammple JSON files, the JSON schema and html generated for the aspect model(s)

# Copyright Information

This model is using the models of the BatteryPass Consortium: https://github.com/batterypass/BatteryPassDataModel
with license CC BY 4.0. (urn:samm:io.BatteryPass.Circularity:1.2.0#)


# Changelog
All notable changes to this model will be documented in this section.

## [1.0.2] - December 2026

Bugfix:

* FIX: remove duplicate values in enumeration :RecycledMaterial ([#184](https://github.com/admin-shell-io/smt-semantic-models/issues/184))

## [1.0.1] - October 2026

Other changes:

* add date to DIN DKE references in descriptions: DIN DKE Spec 99100:2025-02 ([#117](https://github.com/admin-shell-io/smt-semantic-models/issues/117))
* editorial changes in preferred names and description for consistency only (usage of capital and small letters etc.)
* cleanup unused element
* newly generated files .html .json .schema-json
* update licence information if missing

## [1.0.0] - February 2026

for changelog see  [IDTA-02035-7 V1.0, section "Version history"]()

Contained Files:

* Circularity.ttl
* Circularity_shared.ttl
* Namespace.ttl



Dependencies:

@prefix docu: <urn:samm:io.admin-shell.idta.handover_documentation:2.0.0#> .
@prefix shared: <urn:samm:io.admin-shell.idta.shared:3.1.0#> .





