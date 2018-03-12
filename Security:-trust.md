## Security of Jupyter notebooks

A notebook from a different core version, and especially a different user, 
will be tagged as ***"Untrusted"*** due to security concerns.

The best reference here is: http://jupyter-notebook.readthedocs.io/en/stable/security.html 
which contains detailed explanations of:

- Tokens
- Shared security
- Authentication SQLite database: `nbsignatures.db`

The quickest way to **trust** a notebook is the command: 
`jupyter trust /path/to/notebook.ipynb`.
Within the Jupyter browser interface, one can perform
the same operation under the menu item called "File".

A fecon235 notebook obtained directly through git is secure.
Our release tags are cryptographically signed, and can be verified
through a third-party such as GitHub.

---

Revision date : 2018-03-12

