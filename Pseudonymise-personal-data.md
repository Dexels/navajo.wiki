# Pseudonymise personal data

For using production data in develop environments it is important / required to pseudonymise personal data in order to comply with GDPR.

Personal data includes:
* Last name
* First name
* Date of birth
* Bank account number
* E-mail address
* Telephone number
* Address

**A possible pseudonymisation procedure could be:**
1. Collect following personal data in a frequency table: last name, first name, date of birth.
1. Replace last name, first name, date of birth using a weighted randomized procedure from this frequency table
1. Replace e-mail address with lastname@foobar.com
1. Generate a random 10 digit telephone number
1. Randomly pick a zipcode + housenumber from a zipcode table to replace the address data with or use some generator: 
1. Generate a random IBAN bank account number

# Possible automated API to generate random data:
* https://randomkey.io/random-data-api/
* http://randomiban.com/?country=Netherlands
* https://generate.plus/en/address/netherlands-nl

