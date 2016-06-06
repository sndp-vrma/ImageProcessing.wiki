Insufficient filtering for filename passed to delegate's command allows remote code execution during conversion of several file formats

Add the following to your policy.xml:
```
<policy domain="coder" rights="none" pattern="EPHEMERAL" />
<policy domain="coder" rights="none" pattern="HTTPS" />
<policy domain="coder" rights="none" pattern="MVG" />
<policy domain="coder" rights="none" pattern="MSL" />
<policy domain="coder" rights="none" pattern="TEXT" />
```

Go here to check more details:
```
https://imagetragick.com/
```