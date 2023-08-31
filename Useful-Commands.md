# Useful Commands

A collection of useful commands while developing or working with the Union network.

Feel free to update this document if you think it's missing content :)

## Find The x/gov module account

Sometimes, it's necessary to know the `x/gov` module account (or the accounts of other modules). To reveal the `x/gov` module account, run the following:

```sh
uniond query auth accounts --output json | jq '.accounts[] | select(.name == "gov")'
```