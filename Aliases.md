# Aliases

At the core of GSP, the files are referenced using aliases. An alias can be considered much like a namespace in Java, and even follows roughly the same syntax. For example, a file named `Main.gs` placed  inside the src folder would have an alias of `Main`. A file placed in `src/main/Main.gs` would have an alias of `main.Main`. A file named `main.html` in the html directory would have an alias of `main`, and inside the directory `html/main/main.html` would have an alias of `main.main`.

## Advanced Aliases

When using an alias to import a file into another file, there are some keywords you can use in your alias  to reference useful information.

- **empty** An alias that starts with a dot implies that the file you are locating is relative to calling file.
- **#** The hash keyword is a reference to the parent namespace.
- **$** The dollar keyword is a reference to the parent's parent namespace.
- **^** The caret keyword is used to pop up one namespace.

### Examples

**structure**
- (d) src
	- (d) api
		- (f) Api.gs
		- (f) Get.gs
		- (f) GetHandler.gs
		- (d) helper
			- (f) Helper.gs

#### Blank

**scenario**

Import `src/api/helper/Helper.gs` into `src/api/Api.gs`.

**solution**

`import .helper.Helper`

<h3>#</h3>

**scenario**

Import `src/api/GetHandler.gs` into `src/api/Get.gs`.

**solution**

`import .#Handler`

### $

**scenario**

Import `src/api/Api.gs` into `src/api/Get.gs`.

**solution**

`import .$`

### ^

**scenario**

Import `src/api/Api` into `src/api/helper/Helper.gs`.

**solution**

`import .^.#`