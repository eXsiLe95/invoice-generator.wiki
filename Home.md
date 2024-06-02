# Invoice Generator

## Functional requirements

* As a user, I would like to be able to save my data (account data, company data, address, etc.) so that it can be automatically generated on the invoice.
* As a user, I would like to save a customer in order to issue an invoice.
* As a user, I would like to create a project for a customer in order to create items for it.
* As a user, I would like to add items to a project so that they can be billed.
* As a user, I would like to create an invoice for a project with one click in order to be able to send it.
* As a user, I would like to be able to set up automatic invoice generation for a project so that I don't have to generate the invoice myself.

## Data model / schema

### Invoice
* Date
* PayDate (in der Regel Datum + 1 Monat)
* Number (Kombination aus Datum und Zähler, kann automatisch gesetzt werden)
* Text (ggf. mit Variablen)
* AdditionalText (ggf. mit Variablen)
* User (der, der die Rechnung ausstellt)
* Project

### Customer
* ContactInformation
* Project
* Invoice
* User

### User
* ContactInformation

### Fee
* Name
* Amount
* Quantity
* Unit

### Project
* Customer
* Fees
* Aktiv (ja/nein)
* Rhythmus (täglich/wöchentlich/Cron/…)

### ContactInformation {
* User
* Customer
* Salutation
* Name
* CompanyName
* Address
* Bank
* Tax
* Phone
* Mobile
* Email
* Website

### Address

* Street
* Zip
* City

### Bank

* Name
* Iban
* Bic
* Account
* Blz

### Tax

* Id
* Fa

## Glossary

