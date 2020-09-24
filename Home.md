# Welcome to the cmg-data-ingest wiki!

## What is FHIR? 
Fast Healthcare Interoperability Resource (FHIR) is a Health Level (HL) 7 standard for exchanging healthcare information electronically. The FHIR standard is built using resources which when used by themselves or in combination can represent a wide array of data. These base set of resources are enough for most use cases and extensions are available for any information that cannot be structured using base resources. 

https://www.hl7.org/fhir/overview.html 

The resources are broken up into the following categories: foundation, base, clinical, financial, and specialized. Within each of the categories are various resources which have been reviewed and tested for interoperability and meet the HL7 criteria and processes and are given a maturity level (FMM). Even though each resource is reviewed and tested there are still varying degrees of stability; currently there are seven levels of maturity FMM 0 (also known as draft), FMM 1, FMM 2, FMM 3, FMM 4, FMM 5, and normative. 

https://www.hl7.org/fhir/resourcelist.html 

## Overview
Kids First, along with many other models, used a specialized FHIR model that relied heavily on the use of extensions. This allowed for a 1:1 relationship for the data however, interoperability was not supported. After our discussions we came to an agreement that we would veer away from this approach and utilize the existing FHIR resources. This changes how and why we model the data. 

An excel spreadsheet was originally used to show the FHIR mapping and to show the reasoning for the change from extensions to base resources. However, keeping track of the comments as well as having the potential alternatives for the FHIR mapping of data elements in the spreadsheet format was not conducive to accurately showing the thought process behind our choices. We started to look for alternatives and opted to follow the Kids First representation while utilizing additional resources to represent our FHIR mapping. 

Having a centralized location where people can go to see how and why the data was mapped to certain FHIR resources was important to our group. To achieve this we wanted to work within the constraints of our current workflows and avoid adding any new systems. We were already using Slack to facilitate collaboration on the project and took advantage of the integration between Github and Slack. We connected our Github and Slack which gave us the ability to be able to open/close issues, apply labels, etc. to our Github repository all from the Slack channel. This allowed us to go back to previous conversations and categorize them without having to spend an enormous amount of time backlogging information.  


