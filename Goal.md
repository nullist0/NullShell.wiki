## Super-user command  

Support super-user command like 'sudo' in Linux.

## Human-like Pipeline & Redirection  

The character for pipeline and redirection can be hard to use for fresh people. It is good to use other character or human-like word for pipeline and redirection like below.

| Bash Shell Character | This Shell Word |
|:---------------------|----------------:|
|         \|            |       then      |
|          <           |       from      |
|          >           |       into      |
|          ;           |       next      |

To do this change, it needs to distinguish the filename 'from' and the redirection 'from'. So this shell will support the two modes.
1. Basic mode  
This mode says that this shell will use bash shell-like character for redirection and pipeline.

2. Custom mode  
This mode says that this shell will use the human-like character for redirection and pipeline.

## Easy to Extend  

Like bash shell, this shell also needs to be easy to extend.

## Extend options to existing packages.  

It would be useful to extend the existed command. For example, like below
```
ls | grep f
```
```
ls -grep f
```
