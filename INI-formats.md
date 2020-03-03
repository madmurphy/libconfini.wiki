This page contains tables of known or common INI formats.

Commonly used formats
---------------------


#### A clone of `INI_DEFAULT_FORMAT` that gets rid of comments and disabled entries

``` c
#define INI_DEFAULT_FORMAT_IC \
  ((IniFormat) { \
    .delimiter_symbol = INI_EQUALS, \
    .case_sensitive = false, \
    .semicolon_marker = INI_IGNORE, \
    .hash_marker = INI_IGNORE, \
    .section_paths = INI_ABSOLUTE_AND_RELATIVE, \
    .multiline_nodes = INI_MULTILINE_EVERYWHERE, \
    .no_single_quotes = false, \
    .no_double_quotes = false, \
    .no_spaces_in_names = false, \
    .implicit_is_not_empty = false, \
    .do_not_collapse_values = false, \
    .preserve_empty_quotes = false, \
    .disabled_after_space = false, \
    .disabled_can_be_implicit = false \
  })

/* `ini_fton(INI_DEFAULT_FORMAT_IC)` returns 2621 */
```

#### A clone of `INI_UNIXLIKE_FORMAT` that gets rid of comments and disabled entries

``` c
#define INI_UNIXLIKE_FORMAT_IC \
  ((IniFormat) { \
    .delimiter_symbol = INI_ANY_SPACE, \
    .case_sensitive = false, \
    .semicolon_marker = INI_IGNORE, \
    .hash_marker = INI_IGNORE, \
    .section_paths = INI_ABSOLUTE_AND_RELATIVE, \
    .multiline_nodes = INI_MULTILINE_EVERYWHERE, \
    .no_single_quotes = false, \
    .no_double_quotes = false, \
    .no_spaces_in_names = false, \
    .implicit_is_not_empty = false, \
    .do_not_collapse_values = false, \
    .preserve_empty_quotes = false, \
    .disabled_after_space = false, \
    .disabled_can_be_implicit = false \
  })

/* `ini_fton(INI_UNIXLIKE_FORMAT_IC)` returns 2560 */
```

#### A format fast to parse

``` c
#define INI_FAST_FORMAT \
  ((IniFormat) { \
    .delimiter_symbol = INI_EQUALS, \
    .case_sensitive = false, \
    .semicolon_marker = INI_IGNORE, \
    .hash_marker = INI_IGNORE, \
    .section_paths = INI_ABSOLUTE_AND_RELATIVE, \
    .multiline_nodes = INI_NO_MULTILINE, \
    .no_single_quotes = false, \
    .no_double_quotes = false, \
    .no_spaces_in_names = false, \
    .implicit_is_not_empty = false, \
    .do_not_collapse_values = true, \
    .preserve_empty_quotes = true, \
    .disabled_after_space = false, \
    .disabled_can_be_implicit = false \
  })

/* `ini_fton(INI_FAST_FORMAT)` returns 3197501 */
```


Known Formats
-------------


### GNU/Unix


#### /etc/pacman.conf

```c
/*  Original parser: https://git.archlinux.org/pacman.git/plain/src/common/ini.c  */
#define PACMAN_CONF_FORMAT \
    ((IniFormat) { \
        .delimiter_symbol = INI_EQUALS, \
        .case_sensitive = true, /* not sure! */ \
        .semicolon_marker = INI_IS_NOT_A_MARKER, \
        .hash_marker = INI_DISABLED_OR_COMMENT, \
        .multiline_nodes = INI_NO_MULTILINE, \
        .section_paths = INI_ABSOLUTE_ONLY, \
        .no_single_quotes = true, \
        .no_double_quotes = true, \
        .no_spaces_in_names = false, \
        .implicit_is_not_empty = true, \
        .do_not_collapse_values = false, \
        .preserve_empty_quotes = false, \
        .disabled_after_space = false, \
        .disabled_can_be_implicit = true \
    })

/* `ini_fton(PACMAN_CONF_FORMAT)` returns 9163709 */
```


#### /etc/mkinitcpio.conf

```c
#define MKINITCPIO_CONF_FORMAT \
    ((IniFormat) { \
        .delimiter_symbol = INI_EQUALS, \
        .case_sensitive = true, /* not sure! */ \
        .semicolon_marker = INI_IS_NOT_A_MARKER, \
        .hash_marker = INI_DISABLED_OR_COMMENT, \
        .multiline_nodes = INI_NO_MULTILINE, \
        .section_paths = INI_NO_SECTIONS, \
        .no_single_quotes = true, \
        .no_double_quotes = false, \
        .no_spaces_in_names = true, \
        .implicit_is_not_empty = false, \
        .do_not_collapse_values = false, \
        .preserve_empty_quotes = false, \
        .disabled_after_space = false, \
        .disabled_can_be_implicit = false \
    })

/* `ini_fton(MKINITCPIO_CONF_FORMAT)` returns 390077 */
```


#### /etc/samba/smb.conf

```c
/*  Original parser: https://github.com/ndevilla/iniparser  */
#define SAMBA_CONF_FORMAT \
    ((IniFormat) { \
        .delimiter_symbol = INI_EQUALS, \
        .case_sensitive = false, /* not sure! */ \
        .semicolon_marker = INI_DISABLED_OR_COMMENT, \
        .hash_marker = INI_ONLY_COMMENT, \
        .multiline_nodes = INI_NO_MULTILINE, \
        .section_paths = INI_ABSOLUTE_ONLY, \
        .no_single_quotes = true, \
        .no_double_quotes = true, \
        .no_spaces_in_names = false, \
        .implicit_is_not_empty = false, \
        .do_not_collapse_values = false, \
        .preserve_empty_quotes = false, \
        .disabled_after_space = true, \
        .disabled_can_be_implicit = false \
    })

/* `ini_fton(SAMBA_CONF_FORMAT)` returns 4445245 */
```


#### /etc/nsswitch.conf

```c
#define NSSWITCH_CONF_FORMAT \
    ((IniFormat) { \
        .delimiter_symbol = INI_COLON, \
        .case_sensitive = true, /* not sure! */ \
        .semicolon_marker = INI_IS_NOT_A_MARKER, \
        .hash_marker = INI_DISABLED_OR_COMMENT, \
        .multiline_nodes = INI_NO_MULTILINE, \
        .section_paths = INI_NO_SECTIONS, \
        .no_single_quotes = true, \
        .no_double_quotes = true, \
        .no_spaces_in_names = true, \
        .implicit_is_not_empty = false, \
        .do_not_collapse_values = false, \
        .preserve_empty_quotes = false, \
        .disabled_after_space = false, \
        .disabled_can_be_implicit = false \
    })

/* `ini_fton(NSSWITCH_CONF_FORMAT)` returns 521146 */
```


### Microsoft Windows


#### Windows INI files

```c
/*  Original parser: Winbase.h  */
#define WINDOWS_API_FORMAT \
    ((IniFormat) { \
        .delimiter_symbol = INI_EQUALS, \
        .case_sensitive = false, \
        .semicolon_marker = INI_ONLY_COMMENT, \
        .hash_marker = INI_IS_NOT_A_MARKER, \
        .section_paths = INI_ABSOLUTE_ONLY, \
        .multiline_nodes = INI_NO_MULTILINE, \
        .no_single_quotes = false, \
        .no_double_quotes = false, \
        .no_spaces_in_names = false, \
        .implicit_is_not_empty = false, \
        .do_not_collapse_values = false, \
        .preserve_empty_quotes = false, \
        .disabled_after_space = false, \
        .disabled_can_be_implicit = false
    })

/* `ini_fton(WINDOWS_API_FORMAT)` returns 56637 */
```
