# Devolens Software Licensing for AutoLISP

[Devolens](https://devolens.com/) (formerly Cryptolens) helps you license AutoLISP applications for AutoCAD. This .NET wrapper lets your commands verify a signed license file, check its expiration date and identify the current computer without an internet connection.

[Load the library](#initialize-the-library) | [Get the machine code](#get-machine-code) | [Verify a license](#check-license) | [Check expiration](#check-expiration-date)

## Getting started

1. Build the [Visual Studio solution](autolisp-modules/autolisp-modules.sln) and load the DLL in AutoCAD.
2. For a device-locked license, run `getmachinecode` on the customer’s computer. Use the returned ID when activating the license in the Devolens dashboard.
3. Transfer the signed RSA activation file (`.skm`) to the customer’s computer. Keep your RSA public key in the application.
4. Before running a licensed command, verify the file and check the expiration date if the license is time-limited.

## Examples

### Initialize the library

Replace the example path with the location of `autolisp-modules.dll` on your computer. Use double backslashes in AutoLISP strings.

```
(command "_netload" "D:\\autolisp-modules\\bin\\Debug\\autolisp-modules.dll")
```

### Operations

Enter the expressions after `_$` at the console. The next line shows the result.

#### Get machine code

Call `getmachinecode` on the workstation that will run the command. The first item in the returned list is the machine code.

```
_$ (getmachinecode)
("8946477129A8F2A0865CB0BA4B2AC42EF41742E2DB4689B510818BFDFA1365DE")
```

#### Check license

Pass your RSA public key and the path to the `.skm` file to `checklicensefile`. The wrapper verifies the file signature. When `MaxNoOfMachines` is greater than zero, it also checks that the current computer is registered.

```
_$ (checklicensefile "<RSAKeyValue><Modulus>sGbvxwdlDbqFXOMlVUnAF5ew0t0WpPW7rFpI5jHQOFkht/326dvh7t74RYeMpjy357NljouhpTLA3a6idnn4j6c3jmPWBkjZndGsPL4Bqm+fwE48nKpGPjkj4q/yzT4tHXBTyvaBjA8bVoCTnu+LiC4XEaLZRThGzIn5KQXKCigg6tQRy0GXE13XYFVz/x1mjFbT9/7dS8p85n8BuwlY5JvuBIQkKhuCNFfrUxBWyu87CFnXWjIupCD2VO/GbxaCvzrRjLZjAngLCMtZbYBALksqGPgTUN7ZM24XbPWyLtKPaXF2i4XRR9u6eTj5BfnLbKAU5PIVfjIS+vNYYogteQ==</Modulus><Exponent>AQAB</Exponent></RSAKeyValue>" "D:\\activationfile.skm")
(1)
```

Continue only if the result is `(1)`. A result of `(-1)` means the license check failed.

#### Check expiration date

Call `getexpirationdate` with the same two arguments. On success, the first item is the expiration time in seconds since January 1, 1970 UTC. The timestamp below is sample output for a past date.

```
_$ (getexpirationdate "<RSAKeyValue><Modulus>sGbvxwdlDbqFXOMlVUnAF5ew0t0WpPW7rFpI5jHQOFkht/326dvh7t74RYeMpjy357NljouhpTLA3a6idnn4j6c3jmPWBkjZndGsPL4Bqm+fwE48nKpGPjkj4q/yzT4tHXBTyvaBjA8bVoCTnu+LiC4XEaLZRThGzIn5KQXKCigg6tQRy0GXE13XYFVz/x1mjFbT9/7dS8p85n8BuwlY5JvuBIQkKhuCNFfrUxBWyu87CFnXWjIupCD2VO/GbxaCvzrRjLZjAngLCMtZbYBALksqGPgTUN7ZM24XbPWyLtKPaXF2i4XRR9u6eTj5BfnLbKAU5PIVfjIS+vNYYogteQ==</Modulus><Exponent>AQAB</Exponent></RSAKeyValue>" "D:\\activationfile.skm")
(1591262045)
```

If the result is `(-1)`, verification failed. For a time-limited license, compare the returned timestamp with the current Unix time before enabling the command.

## Renewing an offline license

When a customer renews a license, send them an updated [signed license file](https://help.cryptolens.io/examples/offline-verification). The previous file still contains the original expiration date. See [Program.cs](autolisp-modules/Program.cs) for the three functions exposed to AutoLISP.
