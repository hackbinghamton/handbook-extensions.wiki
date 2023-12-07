# Templating
* There are two ways for us to write out templates:
  * HTML w/ inline CSS
  * MJML (Mailjet Markup Language)
  * Either can be used, but straight HTML may have compatibility issues with email clients if the developer is not careful.
     * All email clients have different ways of displaying HTML which is why this is an issue (Outlook especially).
## MJML – Mailjet Markup Language
  * [MJML](https://mjml.io/) is very simple and has plenty of [documentation](https://documentation.mjml.io/) and[ resources](https://mjml.io/resources) for us to use and is definitely the way to go for this task.
  * Both are very similar as MJML has a transpiler (MJML code gets converted into HTML).
     * This is not a bidirectional process; HTML cannot be converted to MJML.
        * There should only be editing done to the MJML code or the final HTML code for tweaking.
     * Formatted very similarly to HTML but has its own tags.
* MJML’s conversion is kept up to date with many popular email clients to keep designs as consistent as possible.
* Includes a set of predefined components that cover common email design elements.
* Uses terminal/PowerShell commands for the conversion process.
* Multiple potential editors (VS Code, sublime, atom, open-source editor,[ online live editor](https://mjml.io/try-it-live))
Issues:
  * The converted MJML → HTML code is very complicated/messy and can be hard to read.
  * Have to learn a new language (it is just like HTML but figured it would be good to note).
## HTML w/ inline CSS (not good)
* The less optimal, but more straightforward method.
* Does not follow typical HTML formatting.
* Sections are made through the use of tables (<td> & <tr>).
* There is only inline CSS styling.


**TODO: primer on SMTP**