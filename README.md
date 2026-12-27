# kdb+/q Learning Notes

Notes and examples from working through [Q for Mortals (q4m3)](https://code.kx.com/q4m3/).

Runnable versions of every example are in [q4m3.q](q4m3.q). Load them in a q session with:

```q
q)\l q4m3.q
```

## Contents

Click a chapter to expand its sections.

<details>
<summary><a href="#1-q-shock-and-awe"><b>1. Q Shock and Awe</b></a></summary>

- [Assignment is an expression](#assignment-is-an-expression)
- [`til`: the first n integers](#til-the-first-n-integers)
- [Operations on whole lists: `1+til 10`](#operations-on-whole-lists-1til-10)
- [No operator precedence: `42+2*til 10`](#no-operator-precedence-422til-10)
- [Join: `,`](#join-)
- [Take: `#`](#take-)
- [Functions (lambdas): `{...}[args]`](#functions-lambdas-args)
- [Over `/`: fold (accumulate) across a list](#over--fold-accumulate-across-a-list)
- [Repeat a function n times with `/`: Fibonacci](#repeat-a-function-n-times-with--fibonacci)
- [1.14 FIFO Allocation](#114-fifo-allocation)
- [Column dictionary → table](#column-dictionary--table)
- [Random dates](#random-dates)
- [Sort a table: `xasc`](#sort-a-table-xasc)
- [qSQL `select` with aggregates and `by`](#qsql-select-with-aggregates-and-by)
- [VWAP by time bucket: `wavg` and `xbar`](#vwap-by-time-bucket-wavg-and-xbar)
- [Max profit (one buy, then one later sell): `mins`](#max-profit-one-buy-then-one-later-sell-mins)
- [Saving and loading files: `set`/`get`, `0:`, `read0`](#saving-and-loading-files-setget-0-read0)
- [IPC: talking to another q process](#ipc-talking-to-another-q-process)
- [Callbacks: the server calls the client back](#callbacks-the-server-calls-the-client-back)
- [Symbols: the backtick `` ` ``](#symbols-the-backtick-)
- [Timestamp vs timespan](#timestamp-vs-timespan)
- [Getting parts of a date: `` `month$dt `` and friends](#getting-parts-of-a-date-monthdt-and-friends)

</details>

<details>
<summary><a href="#2-basic-data-types-atoms"><b>2. Basic Data Types: Atoms</b></a></summary>

- [Type table (the ones to remember)](#type-table-the-ones-to-remember)
- [Integers: long (default), int, short](#integers-long-default-int-short)
- [Floats: float (default) and real](#floats-float-default-and-real)
- [Binary: boolean, byte, guid](#binary-boolean-byte-guid)
- [Text: char vs symbol](#text-char-vs-symbol)
- [Temporal types: all integer counts from 2000.01.01 or midnight](#temporal-types-all-integer-counts-from-20000101-or-midnight)
- [Infinities: no division-by-zero errors](#infinities-no-division-by-zero-errors)
- [Nulls: typed, and always tested with `null`](#nulls-typed-and-always-tested-with-null)

</details>

<details>
<summary><a href="#3-lists"><b>3. Lists</b></a></summary>

- [3.1 Defining lists, `count`, `first`, `last`](#31-defining-lists-count-first-last)
- [3.2 Simple lists: shorter notation per type](#32-simple-lists-shorter-notation-per-type)
- [3.3 Empty and singleton lists](#33-empty-and-singleton-lists)
- [3.4 Indexing](#34-indexing)
- [3.5 Combining lists](#35-combining-lists)
- [3.6 Lists as maps](#36-lists-as-maps)
- [3.7 Nesting and depth](#37-nesting-and-depth)
- [3.8 Iterated indexing vs indexing at depth](#38-iterated-indexing-vs-indexing-at-depth)
- [3.9 Indexing with lists](#39-indexing-with-lists)
- [3.10 Elided (omitted) indices](#310-elided-omitted-indices)
- [3.11 Rectangular lists and matrices](#311-rectangular-lists-and-matrices)
- [3.12 Useful list operations](#312-useful-list-operations)

</details>

<details>
<summary><a href="#4-operators"><b>4. Operators</b></a></summary>

- [4.0 Operators and keywords are functions](#40-operators-and-keywords-are-functions)
- [4.1 No operator precedence: evaluated right to left ("left of right")](#41-no-operator-precedence-evaluated-right-to-left-left-of-right)
- [4.2 Match `~`: identical in shape, type and value](#42-match--identical-in-shape-type-and-value)
- [4.3 Equality and relational operators: atomic, return booleans](#43-equality-and-relational-operators-atomic-return-booleans)
- [4.4 Arithmetic: `+` `-` `*` `%`](#44-arithmetic-----)
- [4.5 Greater `\|` and Lesser `&`](#45-greater--and-lesser-)
- [4.6 Amend `op:`: update in place (like `x += 2` in C or Java)](#46-amend-op-update-in-place-like-x--2-in-c-or-java)
- [4.7 Exponentials: `sqrt` `exp` `log` `xexp` `xlog`](#47-exponentials-sqrt-exp-log-xexp-xlog)
- [4.8 More numeric functions](#48-more-numeric-functions)
- [4.9 Temporal values: integer counts underneath, with no time zones](#49-temporal-values-integer-counts-underneath-with-no-time-zones)
- [4.10 Infinities and nulls in operations](#410-infinities-and-nulls-in-operations)
- [4.11 Alias `::`: a lazy, cached ("memoized") expression](#411-alias--a-lazy-cached-memoized-expression)

</details>

<details>
<summary><a href="#5-dictionaries"><b>5. Dictionaries</b></a></summary>

- [5.1 Basics](#51-basics)
- [5.2 Operations on dictionaries](#52-operations-on-dictionaries)
- [5.3 Column dictionaries: the basis of tables](#53-column-dictionaries-the-basis-of-tables)
- [5.4 Flipping a column dictionary → a table](#54-flipping-a-column-dictionary--a-table)

</details>

<details>
<summary><a href="#6-functions"><b>6. Functions</b></a></summary>

- [6.1.1 Function Definition](#611-function-definition)
- [6.1.2 Notation and Terminology](#612-notation-and-terminology)
- [6.1.3 Function Application](#613-function-application)
- [6.1.4 Functions with No Return Value](#614-functions-with-no-return-value)
- [6.1.5 Prefix Syntax (no brackets, unary only)](#615-prefix-syntax-no-brackets-unary-only)
- [6.1.6 Application of a Name](#616-application-of-a-name)
- [6.1.7 Implicit Parameters `x` `y` `z`](#617-implicit-parameters-x-y-z)
- [6.1.8 Anonymous Functions and Lambdas (dynamic dispatch)](#618-anonymous-functions-and-lambdas-dynamic-dispatch)
- [6.1.9 The Identity Function `::`](#619-the-identity-function-)
- [6.1.10 Functions Are Data](#6110-functions-are-data)
- [6.2 Call-by-Name](#62-call-by-name)
- [6.3.1 Local and Global Variables](#631-local-and-global-variables)
- [6.3.2 Assigning Globals Inside a Function](#632-assigning-globals-inside-a-function)
- [6.4.1 Function Projection (partial application)](#641-function-projection-partial-application)
- [6.4.2 Operator Projection](#642-operator-projection)
- [6.4.3 Multiple Projections](#643-multiple-projections)
- [6.5 Everything Is a Map](#65-everything-is-a-map)
- [6.6 Atomic Functions](#66-atomic-functions)
- [6.7 Iterators](#67-iterators)
- [6.7.1 Unary `each`](#671-unary-each)
- [6.7.2 Each `'` (pairwise, zip)](#672-each--pairwise-zip)
- [6.7.3 Each Left `\:` and 6.7.4 Each Right `/:`](#673-each-left--and-674-each-right-)
- [6.7.5 Cross Product](#675-cross-product)
- [6.7.6 Over `/` for Accumulation (fold / reduce)](#676-over--for-accumulation-fold--reduce)
- [6.7.7 More Over: Iteration (unary f)](#677-more-over-iteration-unary-f)
- [6.7.8 Scan `\` (running Over)](#678-scan--running-over)
- [6.7.9 Each Prior `':`](#679-each-prior-)
- [6.8 General Application](#68-general-application)
- [6.8.1 Apply At `@` (unary)](#681-apply-at--unary)
- [6.8.2 Apply `.` (list of arguments)](#682-apply--list-of-arguments)

</details>

<details>
<summary><a href="#7-transforming-data"><b>7. Transforming Data</b></a></summary>

- [7.1.1 Basic Data Types](#711-basic-data-types)
- [7.1.2 The `type` Operator](#712-the-type-operator)
- [7.1.3 Type of a Variable](#713-type-of-a-variable)
- [7.2 Cast `$`](#72-cast-)
- [7.2.1 Casts that Widen (no information lost)](#721-casts-that-widen-no-information-lost)
- [7.2.2 Casts across Disparate Types](#722-casts-across-disparate-types)
- [7.2.3 Casts that Narrow (information lost)](#723-casts-that-narrow-information-lost)
- [7.2.4 Casting Integral Infinities](#724-casting-integral-infinities)
- [7.2.5 Coercing Types](#725-coercing-types)
- [7.2.6 Cast is Atomic](#726-cast-is-atomic)
- [7.3.1 Data to Strings: `string`](#731-data-to-strings-string)
- [7.3.2 Creating Symbols from Strings: `` `$ ``](#732-creating-symbols-from-strings-)
- [7.3.3 Parsing Data from Strings: `"X"$`](#733-parsing-data-from-strings-x)
- [7.4 Creating Typed Empty Lists](#74-creating-typed-empty-lists)
- [7.5 Enumerations](#75-enumerations)
- [7.5.1 Traditional Enumerations](#751-traditional-enumerations)
- [7.5.2 Data Normalization (by hand, no `$` yet)](#752-data-normalization-by-hand-no--yet)
- [7.5.3 Enumerating Symbols: `` `u$v ``](#753-enumerating-symbols-uv)
- [7.5.4 Using Enumerated Symbols](#754-using-enumerated-symbols)
- [7.5.5 Type of Enumerations](#755-type-of-enumerations)
- [7.5.6 Updating an Enumerated List](#756-updating-an-enumerated-list)
- [7.5.7 Dynamically Appending to an Enumeration Domain: `` `sym? ``](#757-dynamically-appending-to-an-enumeration-domain-sym)
- [7.5.8 Resolving an Enumeration: `value`](#758-resolving-an-enumeration-value)

</details>

<details>
<summary><a href="#8-tables"><b>8. Tables</b></a></summary>

- [8.1.1 Table as Column Dictionary](#811-table-as-column-dictionary)
- [8.1.2 Table Display](#812-table-display)
- [8.1.3 Table-Definition Syntax `([] c1:L1; ...)`](#813-table-definition-syntax--c1l1-)
- [8.1.4 Table Metadata](#814-table-metadata)
- [8.1.5 Records](#815-records)
- [8.1.6 Flipped Column Dictionary vs. List of Records](#816-flipped-column-dictionary-vs-list-of-records)
- [8.2 Empty Tables and Schema](#82-empty-tables-and-schema)
- [8.3 Basic `select` and `update`](#83-basic-select-and-update)
- [8.4.1 and 8.4.2 Keyed Tables](#841-and-842-keyed-tables)
- [8.4.3 Keyed-Table Definition Syntax](#843-keyed-table-definition-syntax)
- [8.4.4 Accessing Records of a Keyed Table](#844-accessing-records-of-a-keyed-table)
- [8.4.5 Retrieving Multiple Records](#845-retrieving-multiple-records)
- [8.4.6 Reverse Lookup](#846-reverse-lookup)
- [8.4.7 Components of a Keyed Table](#847-components-of-a-keyed-table)
- [8.4.8 Tables vs. Keyed Tables: `xkey` and `n!`](#848-tables-vs-keyed-tables-xkey-and-n)
- [8.4.9 and 8.4.10 Compound Primary Key](#849-and-8410-compound-primary-key)
- [8.4.11 Extracting Column Data](#8411-extracting-column-data)
- [8.5 Foreign Keys and Virtual Columns](#85-foreign-keys-and-virtual-columns)
- [8.6 Working with Tables and Keyed Tables](#86-working-with-tables-and-keyed-tables)
- [8.6.1 Appending Records](#861-appending-records)
- [8.6.2 First and Last Records (with t back to its 3 rows)](#862-first-and-last-records-with-t-back-to-its-3-rows)
- [8.6.3 Find `?`](#863-find-)
- [8.6.4 Union with `,`](#864-union-with-)
- [8.6.5 Coalesce `^`](#865-coalesce-)
- [8.6.6 Column Join `,'`](#866-column-join-)
- [8.7 Complex Column Data](#87-complex-column-data)
- [8.7.3 Compound Foreign Key](#873-compound-foreign-key)
- [8.8 Attributes](#88-attributes)
- [8.8.1 Sorted `` `s# ``](#881-sorted-s)
- [8.8.2 Unique `` `u# ``](#882-unique-u)
- [8.8.3 Parted `` `p# ``](#883-parted-p)
- [8.8.4 Grouped `` `g# ``](#884-grouped-g)
- [8.8.5 Remove Attribute `` `# ``](#885-remove-attribute-)

</details>

<details>
<summary><a href="#9-queries-q-sql"><b>9. Queries: q-sql</b></a></summary>

- [9.1 Inserting Records](#91-inserting-records)
- [9.1.0 Append Using Assign `,:`](#910-append-using-assign-)
- [9.1.1 Basic `insert`](#911-basic-insert)
- [9.1.2 Bulk Columnar Insert](#912-bulk-columnar-insert)
- [9.1.3 Insert into Empty Tables](#913-insert-into-empty-tables)
- [9.1.4 Insert and Foreign Keys](#914-insert-and-foreign-keys)
- [9.1.5 Insert into Keyed Tables](#915-insert-into-keyed-tables)
- [9.2 Upsert](#92-upsert)
- [9.2.1 Upsert Replacing Insert](#921-upsert-replacing-insert)
- [9.2.2 Upsert by Name or by Value](#922-upsert-by-name-or-by-value)
- [9.2.3 Upsert on Keyed Tables](#923-upsert-on-keyed-tables)
- [9.2.4 Upsert on Persisted Tables](#924-upsert-on-persisted-tables)
- [9.3 The `select` Template](#93-the-select-template)
- [9.3.1 Syntax](#931-syntax)
- [9.3.2 The Select Phrase](#932-the-select-phrase)
- [9.3.2.1 Result Column Names](#9321-result-column-names)
- [9.3.2.2 The Virtual Column `i`](#9322-the-virtual-column-i)
- [9.3.2.3 `select distinct`](#9323-select-distinct)
- [9.3.2.4 `select[]` (Limit and Sort)](#9324-select-limit-and-sort)
- [9.3.2.5 Select on Nested Columns](#9325-select-on-nested-columns)
- [9.3.3 Filtering with `where`](#933-filtering-with-where)
- [9.3.3.1 Basic `where`](#9331-basic-where)
- [9.3.3.2 `i` in `where` (Paging)](#9332-i-in-where-paging)
- [9.3.3.3 Multiple Where Subphrases](#9333-multiple-where-subphrases)
- [9.3.3.4 Nested (String) Columns in `where`](#9334-nested-string-columns-in-where)
- [9.3.3.5 `fby` in `where` (Filter by a Group Aggregate)](#9335-fby-in-where-filter-by-a-group-aggregate)
- [9.3.4 Grouping and Aggregation](#934-grouping-and-aggregation)
- [9.3.4.1 Aggregation without Grouping](#9341-aggregation-without-grouping)
- [9.3.4.2 Grouping without Aggregation](#9342-grouping-without-aggregation)
- [9.3.4.3 Grouping with Aggregation](#9343-grouping-with-aggregation)
- [9.4 The `exec` Template](#94-the-exec-template)
- [9.5 The `update` Template](#95-the-update-template)
- [9.5.1 Basic `update`](#951-basic-update)
- [9.5.2 `update` with `by`](#952-update-with-by)
- [9.6 The `delete` Template](#96-the-delete-template)
- [9.7 Sorting](#97-sorting)
- [9.8 Renaming and Rearranging Columns](#98-renaming-and-rearranging-columns)
- [9.9 Joins](#99-joins)
- [9.9.1 Implicit Join (Foreign Keys)](#991-implicit-join-foreign-keys)
- [9.9.2 Ad hoc Left Join `lj`](#992-ad-hoc-left-join-lj)
- [9.9.3 Column Lookup](#993-column-lookup)
- [9.9.4 Ad hoc Inner Join `ij`](#994-ad-hoc-inner-join-ij)
- [9.9.5 Equi-join `ej`](#995-equi-join-ej)
- [9.9.6 Plus Join `pj`](#996-plus-join-pj)
- [9.9.7 Union Join `,` and `uj`](#997-union-join--and-uj)
- [9.9.8 As-of Joins `aj`, `aj0`, `asof`](#998-as-of-joins-aj-aj0-asof)
- [9.9.9 Window Join `wj`, `wj1`](#999-window-join-wj-wj1)
- [9.10 Parameterized Queries](#910-parameterized-queries)
- [9.11 Views](#911-views)
- [9.12 Functional Forms](#912-functional-forms)
- [9.12.1 Functional `select`](#9121-functional-select)
- [9.12.2 Functional `exec`](#9122-functional-exec)
- [9.12.3 Functional `update`](#9123-functional-update)
- [9.12.4 Functional `delete`](#9124-functional-delete)
- [9.13 Examples](#913-examples)
- [9.13.1 The `trades` Table](#9131-the-trades-table)
- [9.13.2 The `instrument` Table](#9132-the-instrument-table)
- [9.13.3 Basic Queries](#9133-basic-queries)
- [9.13.4 Meaty Queries](#9134-meaty-queries)
- [9.13.5 Excursion: Pivot Table](#9135-excursion-pivot-table)

</details>

<details>
<summary><a href="#10-execution-control"><b>10. Execution Control</b></a></summary>

- [10.1 Control Flow](#101-control-flow)
- [10.1.1 Basic Conditional Evaluation `$[c; t; f]`](#1011-basic-conditional-evaluation-c-t-f)
- [10.1.2 Extended Conditional Evaluation](#1012-extended-conditional-evaluation)
- [10.1.3 Vector Conditional Evaluation `?[vb; t; f]`](#1013-vector-conditional-evaluation-vb-t-f)
- [10.1.4 `if`](#1014-if)
- [10.1.5 `do` (repeat n times)](#1015-do-repeat-n-times)
- [10.1.6 `while`](#1016-while)
- [10.1.7 Return `:` and Signal `'`](#1017-return--and-signal-)
- [10.1.8 Protected Evaluation (try/catch)](#1018-protected-evaluation-trycatch)
- [10.2 Debugging](#102-debugging)
- [10.3 Scripts](#103-scripts)
- [10.3.1 Creating and Loading a Script](#1031-creating-and-loading-a-script)
- [10.3.2 Blocks (comments and multi-line code)](#1032-blocks-comments-and-multi-line-code)
- [10.3.3 Passing Parameters](#1033-passing-parameters)

</details>

<details>
<summary><a href="#11-io"><b>11. I/O</b></a></summary>

- [11.1 Binary Data](#111-binary-data)
- [11.1.1 File Handles](#1111-file-handles)
- [11.1.2 `hcount` and `hdel`](#1112-hcount-and-hdel)
- [11.1.3 Serializing and Deserializing q Entities](#1113-serializing-and-deserializing-q-entities)
- [11.1.4 Binary Data Files](#1114-binary-data-files)
- [11.1.5 Writing and Reading Binary](#1115-writing-and-reading-binary)
- [11.1.6 Using Apply Amend](#1116-using-apply-amend)
- [11.2 Save and Load on Tables](#112-save-and-load-on-tables)
- [11.3 Splayed Tables](#113-splayed-tables)
- [11.4 Text Data](#114-text-data)
- [11.4.1 Reading and Writing Text Files](#1141-reading-and-writing-text-files)
- [11.4.2 Using `hopen` and `hclose`](#1142-using-hopen-and-hclose)
- [11.4.3 Preparing Text](#1143-preparing-text)
- [11.5 Parsing Records](#115-parsing-records)
- [11.5.1 Fixed-Width Records](#1151-fixed-width-records)
- [11.5.2 Variable-Length Records](#1152-variable-length-records)
- [11.5.3 Key-Value Records](#1153-key-value-records)
- [11.6 Interprocess Communication](#116-interprocess-communication)
- [11.6.1 Communication Handle](#1161-communication-handle)
- [11.6.2 Opening a Connection Handle](#1162-opening-a-connection-handle)
- [11.6.3 Remote Execution](#1163-remote-execution)
- [11.6.4 Synchronous and Asynchronous Messages](#1164-synchronous-and-asynchronous-messages)
- [11.6.5 Processing Messages](#1165-processing-messages)
- [11.6.6 Remote Queries](#1166-remote-queries)
- [11.7 HTTP and WebSockets](#117-http-and-websockets)
- [11.7.1 HTTP Connections](#1171-http-connections)
- [11.7.2 Basic WebSockets](#1172-basic-websockets)
- [11.7.3 Pushing Data to the Browser](#1173-pushing-data-to-the-browser)
- [Chapter 11 summary](#chapter-11-summary)

</details>

<details>
<summary><a href="#12-workspace-organization"><b>12. Workspace Organization</b></a></summary>

- [12.0 Overview](#120-overview)
- [12.1 Namespaces](#121-namespaces)
- [12.2 Contexts](#122-contexts)
- [12.3 Creating Contexts](#123-creating-contexts)
- [12.4 Context as Dictionary](#124-context-as-dictionary)
- [12.5 Expunging from a Context](#125-expunging-from-a-context)
- [12.6 Saving and Loading Contexts](#126-saving-and-loading-contexts)
- [12.7 Working in a Context](#127-working-in-a-context)
- [Chapter 12 summary](#chapter-12-summary)

</details>

<details>
<summary><a href="#13-commands-and-system-variables"><b>13. Commands and System Variables</b></a></summary>

- [13.1 Command Format](#131-command-format)
- [13.1.1 List Tables `\a`](#1311-list-tables-a)
- [13.1.2 Views `\b`](#1312-views-b)
- [13.1.3 Pending Views `\B`](#1313-pending-views-b)
- [13.1.4 Console Size `\c`](#1314-console-size-c)
- [13.1.5 Web Console Size `\C`](#1315-web-console-size-c)
- [13.1.6 Change OS Directory `\cd`](#1316-change-os-directory-cd)
- [13.1.7 Context `\d`](#1317-context-d)
- [13.1.8 Error Trap `\e`](#1318-error-trap-e)
- [13.1.9 Functions `\f`](#1319-functions-f)
- [13.1.10 Garbage Collection `\g`](#13110-garbage-collection-g)
- [13.1.11 Load `\l`](#13111-load-l)
- [13.1.12 GMT Offset `\o`](#13112-gmt-offset-o)
- [13.1.13 Port `\p`](#13113-port-p)
- [13.1.14 Display Precision `\P`](#13114-display-precision-p)
- [13.1.15 Replication `\r`](#13115-replication-r)
- [13.1.16 Slaves `\s`](#13116-slaves-s)
- [13.1.17 Random Seed `\S`](#13117-random-seed-s)
- [13.1.18 Timer `\t`](#13118-timer-t)
- [13.1.19 Elapsed Time `\t expr`](#13119-elapsed-time-t-expr)
- [13.1.20 Time and Space `\ts expr`](#13120-time-and-space-ts-expr)
- [13.1.21 Timeout `\T`](#13121-timeout-t)
- [13.1.22 Reload Passwords `\u`](#13122-reload-passwords-u)
- [13.1.23 Variables `\v`](#13123-variables-v)
- [13.1.24 Workspace `\w`](#13124-workspace-w)
- [13.1.25 Week Offset `\W`](#13125-week-offset-w)
- [13.1.26 Restore a Handler `\x`](#13126-restore-a-handler-x)
- [13.1.27 Date Format `\z`](#13127-date-format-z)
- [13.1.28 Lock a Script `\_`](#13128-lock-a-script-_)
- [13.1.29 Redirect Output `\1` and `\2`](#13129-redirect-output-1-and-2)
- [13.1.30 Operating System Commands](#13130-operating-system-commands)
- [13.1.31 Interrupt: Ctrl-C and Ctrl-Z](#13131-interrupt-ctrl-c-and-ctrl-z)
- [13.1.32 Terminate `\`](#13132-terminate-)
- [13.1.33 Exit `\\`](#13133-exit-)
- [13.2 Command Line Parameters](#132-command-line-parameters)
- [13.2.6 Logging `-l` (the hard one)](#1326-logging--l-the-hard-one)
- [13.3 System Variables `.z.*`](#133-system-variables-z)
- [Chapter 13 summary](#chapter-13-summary)

</details>

<details>
<summary><a href="#14-introduction-to-kdb"><b>14. Introduction to Kdb+</b></a></summary>

- [14.1 Tables in Memory and Serialization](#141-tables-in-memory-and-serialization)
- [14.1.1 Tables and Keyed Tables (recap)](#1411-tables-and-keyed-tables-recap)
- [14.1.2 Foreign Keys and Link Columns](#1412-foreign-keys-and-link-columns)
- [14.1.3 Serializing Tables](#1413-serializing-tables)
- [14.1.4 Operating on Serialized Tables](#1414-operating-on-serialized-tables)
- [14.1.5 The Database View](#1415-the-database-view)
- [14.2 Splayed Tables](#142-splayed-tables)
- [14.2.0 Splaying a Table](#1420-splaying-a-table)
- [14.2.1 Creating Splayed Tables](#1421-creating-splayed-tables)
- [14.2.2 Splayed Tables with Symbol Columns](#1422-splayed-tables-with-symbol-columns)
- [14.2.3 Nested Columns](#1423-nested-columns)
- [14.2.4 Basic Operations](#1424-basic-operations)
- [14.2.5 Operations on a Splayed Directory](#1425-operations-on-a-splayed-directory)
- [14.2.6 Appending](#1426-appending)
- [14.2.7 Manual Operations](#1427-manual-operations)
- [14.2.8 Working with sym Files](#1428-working-with-sym-files)
- [14.2.9 Splayed Tables with Link Columns](#1429-splayed-tables-with-link-columns)
- [14.2.10 Query Execution on Splayed Tables](#14210-query-execution-on-splayed-tables)
- [14.3 Partitioned Tables](#143-partitioned-tables)
- [14.3.1 Partitions](#1431-partitions)
- [14.3.2 Partition Domain](#1432-partition-domain)
- [14.3.3 Creating Partitioned Tables](#1433-creating-partitioned-tables)
- [14.3.4 Working with Partitioned Tables](#1434-working-with-partitioned-tables)
- [14.3.5 Virtual Column `i`](#1435-virtual-column-i)
- [14.3.6 Query Execution on Partitioned Tables](#1436-query-execution-on-partitioned-tables)
- [14.3.7 Map-Reduce](#1437-map-reduce)
- [14.3.8 Multiple Partitioned Tables](#1438-multiple-partitioned-tables)
- [14.3.9 Other Partition Domain Types](#1439-other-partition-domain-types)
- [14.3.10 Partitioned Tables with Links](#14310-partitioned-tables-with-links)
- [14.4 Segmented Tables](#144-segmented-tables)
- [14.4.1 Segments](#1441-segments)
- [14.4.2 Segmentation vs. Partitions](#1442-segmentation-vs-partitions)
- [14.4.3 Creating Segmented Tables](#1443-creating-segmented-tables)
- [14.4.4 Multiple Segmented Tables](#1444-multiple-segmented-tables)
- [14.4.5 Query Execution on Segmented Tables](#1445-query-execution-on-segmented-tables)
- [14.4.6 Balancing Threads and Cores](#1446-balancing-threads-and-cores)
- [14.4.7 Sample Performance Data](#1447-sample-performance-data)
- [14.5 Utilities for Splaying and Partitioning](#145-utilities-for-splaying-and-partitioning)
- [14.6 Kdb+ Database](#146-kdb-database)
- [14.6.1 Comparing to an RDBMS](#1461-comparing-to-an-rdbms)
- [14.6.2 Physical Layout](#1462-physical-layout)
- [14.6.3 Creating and Populating / Startup](#1463-creating-and-populating--startup)
- [14.7 Putting It All Together](#147-putting-it-all-together)
- [14.8 There's No Place Like QHOME](#148-theres-no-place-like-qhome)
- [14.8.1 The Environment Variables](#1481-the-environment-variables)
- [14.8.2 Where q Looks for Files](#1482-where-q-looks-for-files)
- [Chapter 14 summary](#chapter-14-summary)

</details>

<details>
<summary><a href="#misc"><b>Misc</b></a></summary>

- [`cut`](#cut)
- [Each `'` (pairwise, like zip)](#each--pairwise-like-zip)
- [Atomic functions (why q is a "vector language")](#atomic-functions-why-q-is-a-vector-language)
- [Cross product and `raze`](#cross-product-and-raze)

</details>


## 1. Q Shock and Awe

### Assignment is an expression

```q
q)1+a:42
43
q)a
42
```

- q evaluates **right to left**. `a:42` runs first and assigns 42 to `a`.
- Assignment (`:`) also **returns the assigned value**, so `1+` is applied to 42 and the result is `43`.
- `a` itself is still `42`. Only the expression's result is 43.

### `til`: the first n integers

```q
q)til 10
0 1 2 3 4 5 6 7 8 9
```

- `til n` returns a list of the `n` integers from `0` to `n-1`. It works like Python's `range(n)`.
- Lists print with spaces between items, not brackets or commas.
- The result is a **long** (64-bit integer) list. `type til 10` returns `7h`.

### Operations on whole lists: `1+til 10`

```q
q)1+til 10
1 2 3 4 5 6 7 8 9 10
```

- Right to left: `til 10` runs first and gives `0..9`, then `1+` adds 1 to **every item**.
- Arithmetic works on a whole list at once, with no loop. A number and a list combine item by item, and so do two lists of the same length (`1 2 3+10 20 30` gives `11 22 33`).
- `1+til n` is the usual way to get `1..n`.

### No operator precedence: `42+2*til 10`

```q
q)42+2*til 10
42 44 46 48 50 52 54 56 58 60
```

- Evaluated strictly right to left: `til 10` → `0..9`, then `2*` → `0 2 4 .. 18`, then `42+` → `42 44 .. 60`.
- q has **no operator precedence**. `*` does not bind tighter than `+`; only position matters.
- Watch out: `2*3+4` is `14` in q (`2*(3+4)`), not `10`. Use parentheses to force the order: `(2*3)+4` gives `10`.
- Pattern: `start+step*til n` gives an arithmetic sequence.

### Join: `,`

```q
q)1 2 3,4 5
1 2 3 4 5
```

- `,` (join) joins two lists end to end.
- It also works with single values: `1,2` gives `1 2`, and `0,1 2 3` gives `0 1 2 3`.
- Unlike `+`, the two sides don't need the same length.

### Take: `#`

```q
q)2#til 10            / first 2 items
0 1
q)-2#til 10           / negative takes from the end
8 9
```

**Taking more items than the list has wraps around to the start:**

```q
q)5#1 2               / repeats the list until it has 5 items
1 2 1 2 1
q)12#til 10
0 1 2 3 4 5 6 7 8 9 0 1
q)-5#1 2 3            / wraps from the end; the result still ends with the last item
2 3 1 2 3
q)3#42                / a single value is repeated
42 42 42
q)0#til 10            / empty list of the same type
`long$()
```

**Typed empty lists with `0#`:** taking 0 items keeps the **type** of the right side, so `0#x` is the usual way to make an empty list of a given type:

```q
q)0#1 2 3              / from a list
`long$()
q)0#0                  / from a single value
`long$()
q)0#`                  / from the empty symbol
`symbol$()
q)0#0.0
`float$()
q)0#""                 / an empty string
""
q)type 0#`
11h
q)type ()              / () is a general (untyped) empty list
0h
```

- An empty list prints as `` `type$() ``, the type name followed by `$()`.
- This matters when building tables and lists one item at a time. Starting from `` 0#` `` gives a symbol list, while `()` has no type until something is added.

**Strings are lists of characters, so take works on them too:**

```q
q)3#"hello"
"hel"
q)-3#"hello"
"llo"
```

**Shape a list into a matrix:** a left argument of 2 numbers gives rows and columns:

```q
q)2 3#til 6
0 1 2
3 4 5
q)3 3#1 0 0 0          / wrap-around makes an identity matrix
1 0 0
0 1 0
0 0 1
```

**Take from dictionaries and tables:**

```q
q)`a`c#`a`b`c!1 2 3    / a list of keys picks entries from a dictionary
a| 1
c| 3
q)t:([] a:1 2 3; b:`x`y`z)
q)2#t                  / first 2 rows
a b
---
1 x
2 y
q)-1#t                 / last row
a b
---
3 z
```

**Compare with drop `_`**, which removes items instead of keeping them:

```q
q)2_til 10
2 3 4 5 6 7 8 9
q)-2_til 10
0 1 2 3 4 5 6 7
```

### Functions (lambdas): `{...}[args]`

```q
q){a:x*x;b:y*y;a+b}[3;4]
25
```

- `{...}` defines a function. Here it is called right away with the arguments in brackets, separated by `;`.
- **Implicit parameters:** `x`, `y`, `z` are the first, second and third arguments. You don't need to declare them.
- Statements inside the function are separated by `;`, and the **value of the last statement is returned**. No `return` keyword is needed.
- `a` and `b` are **local** to the function. They don't overwrite a global `a` (for example the `a:42` set earlier).
- Here: `a:3*3` → 9, `b:4*4` → 16, `a+b` → 25.

### Over `/`: fold (accumulate) across a list

`+` on its own works item by item. To **add up** a list, you need a higher-order function that turns `+` into something that runs across the list. In functional programming this is called a **fold**. In q it is **Over** (`/`).

How it works: start with an initial value in an **accumulator**, then combine each item into the accumulator in turn. When the list runs out, the accumulator holds the result.

```q
q)(+/) 1 2 3 4 5        / ((((1+2)+3)+4)+5)
15
q)0 +/ 1 2 3 4 5        / explicit initial accumulator 0: (((((0+1)+2)+3)+4)+5)
15
q)+/[0;1 2 3 4 5]       / same, written with brackets
15
q)10 +/ 1 2 3           / initial value 10
16
```

- `(+/)` without an initial value uses the **first item** as the starting accumulator.
- Writing `(+/)` in parentheses makes it clear that `+/` is a single function.
- **Gotcha:** `/` must come **right after** the function (`+/`). With a space or at the start of a line (` /`), `/` starts a **comment**.

**Any two-argument function can be folded:**

```q
q)(*/) 1+til 10         / product: 10 factorial
3628800
q)(|/) 20 10 40 30      / | is max, so this is the largest item
40
q)(&/) 20 10 40 30      / & is min, so this is the smallest item
10
q)(,/) (1 2;3 4;5)      / join all the lists together
1 2 3 4 5
```

**Scan `\` shows each step of the accumulator** (a running total):

```q
q)(+\) 1 2 3 4 5
1 3 6 10 15
q)(*\) 1 2 3 4 5
1 2 6 24 120
```

- `/` returns only the **final** value. `\` returns **every intermediate** value.
- q has built-in versions of the common ones: `sum`, `prd`, `max`, `min`, `raze` (= `,/`), `sums` (= `+\`), `prds` (= `*\`).

```q
q)sum 1+til 10          / same as (+/): only the final total
55
q)sums 1+til 10         / same as (+\): running total at every step
1 3 6 10 15 21 28 36 45 55
```

- The last item of `sums` always equals `sum`.

### Repeat a function n times with `/`: Fibonacci

The function on its own adds the next Fibonacci number to the end of the list:

```q
q){x,sum -2#x}[1 1 2]
1 1 2 3
```

| Step | Expression | Result |
|---|---|---|
| 1 | `-2#x` | `1 2` (last 2 items) |
| 2 | `sum -2#x` | `3` |
| 3 | `x,sum -2#x` | `1 1 2 3` (put the sum on the end) |

> **Note:** `x` is the input (the list so far). `sum -2#x` is only the next number. The **output** is `x,sum -2#x` (old list + new number), and it becomes the next `x`.

Run it 10 times:

```q
q)10 {x,sum -2#x}/ 1 1
1 1 2 3 5 8 13 21 34 55 89 144
```

- This is **not** a fold. The function takes **one** argument, so the number on the left (`10`) is **how many times to run it**, not a starting accumulator.
- `n f/ x` means "apply `f` to `x`, `n` times, feeding each result back in".
- It starts with 2 items and adds 1 each time, so the result has 12.

Swap `/` for `\` to see each step:

```q
q)3 {x,sum -2#x}\ 1 1
1 1
1 1 2
1 1 2 3
1 1 2 3 5
```

**Summary:** with a two-argument function (`+/`), `/` folds across a list. With a one-argument function and a number on the left, `/` repeats the function that many times.

### 1.14 FIFO Allocation

Use up the oldest buys first. The trick: turn the buys into running totals (`sums`), cap them at the sell amount (`&` = min), then turn them back into amounts per buy (`deltas`).

```q
q)buys:2 1 4 3 5 4f
q)deltas 12&sums buys                            / one sell of 12
2 1 4 3 2 0f
q)sells:2 4 3 2f
q)deltas each deltas sums[sells] &\: sums[buys]  / several sells: rows=sells, cols=buys
2 0 0 0 0 0
0 1 3 0 0 0
0 0 1 2 0 0
0 0 0 1 1 0
```

- `&\:` (each-left) applies `&` with each item on the left, giving one row per sell.

**Walkthrough, following sell 2 (amount 4).** `sums sells` = `2 6 9 11`, so after sell 2, **6** units have been sold in total.

```
6&sums buys      → 2 3 6 6 6 6     sells 1 and 2 together (running totals)
2&sums buys      → 2 2 2 2 2 2     sell 1 alone
subtract         → 0 1 4 4 4 4     sell 2 only        ← deltas (down the rows)
deltas           → 0 1 3 0 0 0     amount per buy     ← deltas each (across each row)
```

- `deltas` on a matrix subtracts whole rows (down). `deltas each` works inside each row (across).

### Column dictionary → table

```q
q)dc:`c1`c2!(10 20 30; 1.1 2.2 3.3)
q)dc
c1| 10  20  30
c2| 1.1 2.2 3.3
q)dc[`c1]              / look up a key → the whole column
10 20 30
q)dc[`c2;1]            / key, then index → one value
2.2
q)flip dc              / flip a column dictionary → a table
c1 c2
------
10 1.1
20 2.2
30 3.3
```

- `keys!values` makes a dictionary. Here the keys are the symbols `` `c1`c2 `` and the values are 2 lists of the same length.
- A dictionary whose values are same-length lists is a **column dictionary**. `flip` turns it into a **table**, which is how q stores tables.

### Random dates

```q
q)dts:2015.01.01+1000000?31
```

- `n?m` gives `n` random integers from `0` to `m-1` (`5?31` → e.g. `12 3 27 0 19`).
- `date+n` moves forward `n` days (a date is stored as days since 2000.01.01). The result is 1 million random dates in January 2015.

### Sort a table: `xasc`

```q
q)trades:`dt`tm xasc trades
```

- Sorts the table ascending by `dt`, then by `tm` for rows with the same date, and saves the result back to `trades`. `xasc` doesn't change the table in place.
- `xdesc` sorts descending. `xasc` also gives the first sort column the sorted attribute (`s`), which makes searches on it faster.

### qSQL `select` with aggregates and `by`

```q
q)select avg px, avg vol from trades          / one row: averages over the whole table
q)select avg px, avg vol by sym from trades   / one row per sym (a keyed table)
```

- `avg px` gives a result column that is still named `px`.
- `by sym` groups the rows by `sym` and calculates the averages for each group. `sym` becomes the key column, shown to the left of the `|`.

### VWAP by time bucket: `wavg` and `xbar`

```q
q)select vwap:vol wavg px by sym,bkt:100000000 xbar tm from trades
```

- Gives the VWAP (volume-weighted average price) for each `sym` and each 100 ms time bucket.
- `name:expr` names a result column (`vwap`, `bkt`).

**`w wavg x`**: weighted average, `sum[w*x] % sum w`

```q
q)1 1 1 wavg 10 20 30          / equal weights = ordinary avg
20f
q)100 300 wavg 10 11           / (100*10 + 300*11) % 400
10.75
```

**`n xbar x`**: round down to a multiple of `n` (puts each value in a bucket)

```q
q)5 xbar 0 3 5 7 11
0 0 5 5 10
q)15 xbar 09:07 09:20 09:44    / minute type: 15-minute buckets
09:00 09:15 09:30
```

- `tm` is a timespan, counted in nanoseconds, so `100000000 xbar tm` makes 100 ms buckets.

### Max profit (one buy, then one later sell): `mins`

```q
q)select max px-mins px from trades where sym=`aapl
```

`max-min` is wrong, because the high might come **before** the low. Instead, for each possible sell day, look back for the cheapest buy so far:

```q
q)px:15 10 12 8 11 9
q)mins px              / running minimum = best buy so far
15 10 10 8 8 8
q)px-mins px           / profit if I sell today
0 0 2 0 3 1
q)max px-mins px       / buy 8, sell 11 (not 15-8: the 15 came first)
3
```

- Max drawdown (the worst fall from a high): `max (maxs px)-px` → `7` here.

### Saving and loading files: `set`/`get`, `0:`, `read0`

```q
q)t:([] c1:`a`b`c; c2:1.1 2.2 3.3)
```

A symbol starting with `:` is a **file handle**: `` `:/q4m/examples/t ``. On Windows, `/q4m/...` means the current drive, e.g. `C:\q4m\...`.

**Binary save and load:** fast, and keeps the types

```q
q)`:/q4m/examples/t set t        / save; returns the handle
`:/q4m/examples/t
q)get `:/q4m/examples/t          / load the same table back
c1 c2
------
a  1.1
b  2.2
c  3.3
```

**Save as CSV:** the two `0:`s do different jobs (read right to left)

```q
q)csv 0: t                       / step 1: table → CSV text lines (csv is just ",")
"c1,c2"
"a,1.1"
"b,2.2"
"c,3.3"
q)`:/q4m/examples/t.csv 0: csv 0: t   / step 2: write the lines to a file
```

**Read raw lines:** no parsing

```q
q)read0 `:/q4m/examples/t.csv
"c1,c2"
"a,1.1"
"b,2.2"
"c,3.3"
```

**Parse the CSV back into a table:**

```q
q)("SF"; enlist ",") 0: `:/q4m/examples/t.csv
c1 c2
------
a  1.1
b  2.2
c  3.3
```

- `"SF"` gives one type letter per column: `S` symbol, `F` float. Others: `I` int, `J` long, `D` date, `T` time, `*` string, a space to skip a column.
- `enlist ","` means the first line is the header, so the result is a table. With a plain `","`, every line is read as data and you get a list of columns.
- CSV doesn't store types, which is why you supply them when reading.

| Command | Does |
|---|---|
| `` `:f set t `` / `` get `:f `` | binary save / load |
| `` `:f.csv 0: csv 0: t `` | table → CSV text → file |
| `` read0 `:f `` | file → raw lines |
| `` ("SF";enlist ",") 0: `:f `` | CSV file → table |

### IPC: talking to another q process

```q
/ server session
q)\p 5042                     / listen on port 5042
q)\p                          / check the port
5042i
q)f:{x*y}                     / a function clients can call

/ client session
q)h:hopen `:localhost:5042    / open a connection (`:host:port), h = handle
q)h "6*7"                     / send a string to run on the server (dev only, unsafe)
42
q)h (`f; 6; 7)                / call server function f by name with arguments (safer)
42
q)hclose h                    / close the connection
```

**Async call: `neg h`** (send and don't wait)

```q
q)echo:{show x}               / server: prints its argument
q)(neg h) (`echo; 42)         / client: returns at once, nothing comes back
42                            / ...printed on the SERVER console
```

- `h (...)` is sync: the client waits and gets the result. `(neg h) (...)` is async: no waiting, and no result comes back.

### Callbacks: the server calls the client back

The client sends the work plus the name of its own function. The server does the work, then calls that function on the client with the result.

```q
/ server
q)rsvp:{[arg;cb] show arg; (neg .z.w) (cb; 43); show `done;}

/ client
q)echo:{show x}                    / the function the server will call back
q)(neg h) (`rsvp; 42; `echo)       / server fn, its arg, callback name
q)43                               / printed on the client by echo

/ server console shows: 42 then `done
```

- `{[arg;cb] ...}` uses **named parameters** in place of `x` and `y`.
- `.z.w` is the handle of **who called** (the connection back to the client). It's set during each remote call.
- `(neg .z.w) (cb; 43)` asynchronously calls `` `echo `` on the client with `43`.
- The `;` at the end of the function makes it return nothing locally. The result was already sent back.
- The client **must** call asynchronously (`neg h`). If it used sync `h`, it would block waiting for `rsvp`, `rsvp` would be trying to call the client, and the two would **deadlock**.

### Symbols: the backtick `` ` ``

A backtick makes a **symbol**: a name used as data. `apple` is the variable apple (q looks up its value), while `` `apple `` is the name itself.

```q
q)`apple`banana            / symbol list (no spaces); type 11h, a single one is -11h
q)`                        / the empty (null) symbol
q)string `apple            / symbol → string
"apple"
q)`$"hello world"          / string → symbol
`hello world
```

Where you'll see it:

```q
q)select from trades where sym=`aapl   / values in data
q)`dt`tm xasc trades                   / column names
q)cols t                               / → `c1`c2
q)d:`a`b`c!1 2 3; d `b                 / dictionary keys → 2
q)`int$12:00:00.000                    / type names in casts → 43200000i
q)`:q4m/examples/t set t               / file handle (`: prefix)
q)h:hopen `:localhost:5042             / network handle
q)h (`f; 6; 7)                         / function name for a remote call
q)get `a                               / variable name: read a
q)`a set 100                           / variable name: set a
```

- **Gotcha:** a single symbol directly before `#` is read as an **attribute**: `` `s#t `` marks `t` as sorted, it doesn't take column `s`. To take one column, use `` (enlist `c1)#t ``.

### Timestamp vs timespan

```q
q)2015.01.01D09:30:00.000000000    / timestamp (-12h): a point in time, ns since 2000.01.01
q)0D09:30:00.000000000             / timespan (-16h): a duration or time of day, in ns
q)2015.01.02D10:00 - 2015.01.01D09:00   / timestamp − timestamp = timespan
1D01:00:00.000000000
q)2015.01.01 + 0D09:30             / date + timespan = timestamp
2015.01.01D09:30:00.000000000
```

- A date before the `D` makes a timestamp; a number of days before it makes a timespan. Now: `.z.p` (timestamp), `.z.n` (timespan).

### Getting parts of a date: `` `month$dt `` and friends

`` `month$dt `` = cast `dt` to the type named `` `month ``. The backtick makes `month` a name used as data, like `cast("month", dt)` in Python or `cast(Type.MONTH, dt)` in Java. Without it, q looks for a variable called `month`.

```q
q)dt:2014.01.01
q)`month$dt          / month value (type -13h), day removed
2014.01m
q)`int$2014.01m      / stored as months since 2000.01
168i
q)`month$2014.01.01 2014.01.31 2014.02.15   / any day in a month → same month
2014.01 2014.01 2014.02m
```

| Cast | Result | Meaning |
|---|---|---|
| `` `month$dt `` | `2014.01m` | month **value** |
| `` `year$dt `` | `2014i` | year number |
| `` `mm$dt `` | `1i` | month **number** (1 to 12) |
| `` `dd$dt `` | `1i` | day of the month |
| `` `week$dt `` | `2013.12.30` | Monday of that week |

```q
q)dt.year            / dot shortcut on a variable holding a date
2014i
q)dt.month
2014.01m
q)select sum vol by `month$dt from trades   / group by month
```

- `` `month$dt `` gives a month **value** (`2014.01m`). `` `mm$dt `` gives just the **number** (`1i`).
- Like dates and times, a month is a count underneath (months since 2000.01), shown in a readable form.

## 2. Basic Data Types: Atoms

An **atom** is a single value of one type. A negative `type` means an atom, and a positive `type` means a list of that type.

### Type table (the ones to remember)

| Type | Char | Num | Example | Null | Java |
|---|---|---|---|---|---|
| boolean | b | 1 | `1b` | `0b` | boolean |
| guid | g | 2 | (generated) | `0Ng` | UUID |
| byte | x | 4 | `0x2a` | `0x00` | byte |
| short | h | 5 | `42h` | `0Nh` | short |
| int | i | 6 | `42i` | `0Ni` | int |
| **long** | j | 7 | `42` | `0N` | long |
| real | e | 8 | `4.2e` | `0Ne` | float |
| **float** | f | 9 | `4.2` | `0n` | double |
| char | c | 10 | `"z"` | `" "` | char |
| **symbol** | s | 11 | `` `zaphod `` | `` ` `` | String (interned) |
| **timestamp** | p | 12 | `2015.01.01D09:30:00.000000000` | `0Np` | Instant |
| month | m | 13 | `2006.07m` | `0Nm` | |
| **date** | d | 14 | `2006.07.21` | `0Nd` | LocalDate |
| datetime (deprecated) | z | 15 | `2006.07.21T09:13:39` | `0Nz` | |
| **timespan** | n | 16 | `0D12:00:00.000000000` | `0Nn` | Duration |
| minute | u | 17 | `23:59` | `0Nu` | |
| second | v | 18 | `23:59:59` | `0Nv` | |
| time | t | 19 | `09:01:02.042` | `0Nt` | LocalTime (ms) |
| table / dict / function | | 98 / 99 / 100 | | | |

- The **Char** letter is used in casts and parsing (`"D"$"2015.01.01"`, CSV `"SF"`) and in `meta` output. It's also the literal suffix (`42h`, `42i`, `1b`).
- Type names like `int` and `date` aren't reserved words, but don't use them as variable names.

### Integers: long (default), int, short

```q
q)42          / long (8 bytes); 42j is the same
42
q)-123h       / short (2 bytes): h is required
-123h
q)1234567890i / int (4 bytes): i is required
1234567890i
```

- Arithmetic **promotes** automatically (`1h+1` → long). But adding a narrower value to a list of a wider type **in place** is an error, not a promotion. This keeps table columns a single type.

### Floats: float (default) and real

```q
q)3.14159265  / float (8 bytes, about 15 digits); display rounds to 7
3.141593
q)1.0         / shown without the .0
1f
q)1.234e7     / scientific notation: here e is the exponent, not a type
1.234e+07
q)12.34e      / real (4 bytes, about 6 digits): avoid it, always use float
12.34e
q)\P 16       / show up to 16 digits (\P 0 = all 17)
```

### Binary: boolean, byte, guid

```q
q)42+1b       / booleans are numbers in arithmetic
43
q)base:100; flag:1b
q)base+flag*42   / no if needed: adds 42 only when flag is 1b
142
q)0x2a        / byte: 0x followed by 2 hex digits
0x2a
q)1+0x29
42
q)-2?0Ng      / 2 new GUIDs (negative = random seed; use this in production)
q)"G"$"61f35174-90bc-a48a-d88f-e15e4a377ec8"   / parse a GUID string
```

- There are no `true`/`false` keywords: use `1b` and `0b`.
- `2?0Ng` (positive) gives the **same** GUIDs in every new session, which is useful for tests only.

### Text: char vs symbol

```q
q)"q"         / char: one character
q)"\""        / escapes: \" \\ \n \r \t, and \142 = octal for "b"
q)`zaphod     / symbol: one atomic piece of text
q)`a~"a"      / a symbol is NOT a char or a string
0b
q)`$"A symbol with blanks"   / make any symbol by casting a string
```

- `~` is **match** (identical in type and value).
- You can't get at the characters inside a symbol. A string is a **list of chars** (chapter 3).

### Temporal types: all integer counts from 2000.01.01 or midnight

| Type | Literal | Counts | Since |
|---|---|---|---|
| date | `2015.01.01` | days | 2000.01.01 |
| month | `2015.01m` | months | 2000.01 |
| timestamp | `2015.01.01D12:00:00.000000000` | nanoseconds | 2000.01.01 |
| time | `12:00:00.000` | milliseconds | midnight |
| timespan | `12:00:00.000000000` (optional `0D`) | nanoseconds | midnight |
| minute | `12:00` | minutes | midnight |
| second | `12:00:00` | seconds | midnight |

```q
q)2000.01.01=0                  / dates are day counts
1b
q)`int$2000.02.01
31i
q)2015.1.1                      / leading zeros are required
'2015.1.1
q)12:00:00.000=12*60*60*1000    / time = milliseconds
1b
q)`long$12:34:56.123456789      / timespan = nanoseconds
45296123456789
q)`long$2014.11.22D17:43:40.123456789
469993420123456789
q)`date$2014.11.22D17:43:40.123456789       / split a timestamp
2014.11.22
q)`timespan$2014.11.22D17:43:40.123456789
0D17:43:40.123456789
q)`int$2015.01m
180i
q)2014.11                       / GOTCHA: without m this is a float!
2014.11
q)2015.07m=2015.07.01           / the first day of a month equals the month
1b
q)12:34:56=12:34:56.000         / different units, same clock position → equal
1b
```

- **datetime** (`T`, stored as a fractional float day count) is deprecated. Use **timestamp** (`D`), especially for keys and joins.
- Extract parts with a cast (`` `mm$dt ``, `` `dd$dt ``, `` `month$dt ``) instead of dot notation (`dt.mm`), which doesn't work inside functions.
- To get the milliseconds of a time: `` (`int$12:34:56.789) mod 1000 `` → `789`.

### Infinities: no division-by-zero errors

| Literal | Meaning |
|---|---|
| `0w` / `-0w` | float +/- infinity |
| `0n` | float null (NaN) |
| `0W` / `-0W` | long +/- infinity |
| `0N` | long null |

```q
q)1%0         / % is divide, and it always returns a float
0w
q)-1%0
-0w
q)0%0
0n
q)42<0W       / integer infinities are for comparisons
1b
q)0W+1        / GOTCHA: integer overflow isn't trapped; it wraps around
0N
```

- q prefers returning a result over raising an error, so a long calculation doesn't stop partway.
- Order for longs: `0N < -0W < normal values < 0W`. `0N` is the smallest long bit pattern.

### Nulls: typed, and always tested with `null`

- Each type has its **own** null (`0N`, `0n`, `0Nd`, `` ` ``, ...), the same size as a normal value. There's no single `NULL` like in SQL or Java.
- boolean, byte and char have **no real null**. `0b`, `0x00` and `" "` stand in for it, so you can't tell "missing" from false, 0 or a blank.
- `""` is an **empty string** (an empty list of chars), not a null char.

```q
q)null 42
0b
q)null 0N
1b
q)null `
1b
q)null " "
1b
```

- **Always use `null`** rather than `= 0N`. It works for any type, so you don't need the right null literal.

## 3. Lists

Everything in q is built from lists: a dictionary is a pair of lists, a table is a special dictionary, and a keyed table is a pair of tables. Think of q lists as **dynamic arrays**, not linked lists: they're contiguous in memory, you append at the end, and indexing is fast.

- **Simple list** = all atoms of one type (a vector): the fastest kind, with compact storage.
- **General list** = anything else (mixed types or nested lists), `type` `0h`.

### 3.1 Defining lists, `count`, `first`, `last`

General notation: items in `( )` separated by `;`.

```q
q)(1; 1.1; `1)                        / mixed → general list, one item per line
1
1.1
`1
q)(1;2;3)                             / all longs → shown as a simple list
1 2 3
q)("a";"b";"c";"d")
"abcd"
q)(`Life;`the;`Universe;`and;`Everything)
`Life`the`Universe`and`Everything
q)(-10.0; 3.1415e; 1b; `abc; "z")
-10f
3.1415e
1b
`abc
"z"
q)((1; 2; 3); (4; 5))                 / nested
1 2 3
4 5
q)((1; 2; 3); (`1; "2"; 3); 4.4)
1 2 3
(`1;"2";3)
4.4
q)L1:(1;2;3)
q)L2:("z";"a";"p";"h";"o";"d")
q)L3:((1; 2; 3); (`1; "2"; 3); 4.4)
q)count L1
3
q)count 42              / an atom has count 1 (but it isn't a list)
1
q)count `zaphod
1
q)first (1; 2; 3)
1
q)last (1; 2; 3)
3
```

- Lists are **ordered**: `(1;2)` and `(2;1)` are different. SQL tables are unordered sets; q tables keep their order, which makes time series natural.

### 3.2 Simple lists: shorter notation per type

q **automatically converts** a general list to a simple list when all items are atoms of the same type.

```q
q)(100;200;300)
100 200 300
q)100 200 300~(100; 200 ; 300)        / ~ = match (identical)
1b
q)(1h; 2h; 3h)                        / the suffix applies to the WHOLE list
1 2 3h
q)(100i; 200i; 300i)
100 200 300i
q)(1; 2; 3h)                          / mixed long/short → general
1
2
3h
```

**Floats**

```q
q)123.4567 9876.543 99
123.4567 9876.543 99
q)1.0 2.0 3.0                         / whole floats shown with a trailing f
1 2 3f
q)1 2 3f~1.0 2.0 3.0
1b
q)1.1 2 3.3~1.1 2.0 3.3               / an integer among floats is read as a float
1b
```

**Booleans, bytes, GUIDs**

```q
q)(0b;1b;0b;1b;1b)                    / booleans: digits with no spaces, then b
01011b
q)(0x20;0xa1;0xff)                    / bytes: one 0x, then the hex digits
0x20a1ff
q)0x20a1ff~(0x20;0xa1;0xff)
1b
q)3?0Ng                               / GUIDs: separated by spaces
```

- A boolean list uses **1 byte per item**. It is not packed into bits.

**Symbols**: no spaces between them

```q
q)`Life`the`Universe`and`Everything
`Life`the`Universe`and`Everything
q)`bad `news                          / spaces → error
'bad
```

**Strings = lists of chars**

```q
q)("s"; "t"; "r"; "i"; "n"; "g")
"string"
q)"string"="text"                     / = compares item by item → lengths must match
'length
q)"string"~"text"                     / ~ compares whole values
0b
```

**Temporal lists**: separated by spaces. When you mix temporal types, q converts them all to **one type** instead of making a general list (unlike numbers).

```q
q)(2000.01.01; 2001.01.01; 2002.01.01)
2000.01.01 2001.01.01 2002.01.01
q)(00:00:00.000; 00:00:01.000; 00:00:02.000)
00:00:00.000 00:00:01.000 00:00:02.000
q)12:34 01:02:03                      / minute + second → all seconds
12:34:00 01:02:03
q)01:02:03 12:34
01:02:03 12:34:00
q)01:02:03 12:34 11:59:59.999u        / a suffix forces the type (u = minute)
01:02 12:34 11:59
```

### 3.3 Empty and singleton lists

```q
q)()                                  / general empty list: prints nothing
q)L:()
q).Q.s1 L                             / .Q.s1 = any value → one-line string (shows hidden values)
"()"
q)enlist 42                           / a singleton: you can't write (42), that's just 42
,42
q)"a"                                 / a char atom, NOT a 1-char string
"a"
q)enlist "a"                          / a 1-char string
,"a"
q)enlist 1 2 3                        / a singleton holding a list (display is confusing)
1 2 3
q)enlist (10 20 30; `a`b`c)
10 20 30 a b c
```

- `,` in the display means a **1-item list**. You can't type `,42` in q to make one; use `enlist`.

### 3.4 Indexing

Indices run from `0` to `count-1`. There is **no item at index `count`**, which is a common mistake.

```q
q)(100; 200; 300)[0]
100
q)100 200 300[0]
100
q)L:100 200 300
q)L[1]
200
q)L[2]
300
q)L[3]                                / out of range → null, NOT an error
0N
```

**Indexed assignment**: the type must match exactly in a simple list

```q
q)L:1 2 3
q)L[1]:42
q)L
1 42 3
q)L:100 200 300
q)L[1]:42h                            / short into a long list: no promotion
'type
```

**Index domain**: a wrong index type is an error; out of range gives the null of item 0's type

```q
q)L:(-10.0; 3.1415e; 1b; `abc; "z")
q)L[1.0]
'type
q)L1:1 2 3 4
q)L1[4]                               / index = count → out of range
0N
q)L2:1.1 2.2 3.3
q)L2[-1]
0n
q)L3:(`1; 2; 3.3)
q)L3[0W]                              / null of item 0's type (symbol)
`
```

**Empty index and `::` (the nil item)**

```q
q)L:10 20 30 40
q)L[]                                 / no index → the whole list
10 20 30 40
q).Q.s1 L[()]                         / an empty-list index → an empty list
"()"
q)L[::]                               / :: = an explicit "all"
10 20 30 40
```

**Using `::` to keep a list general**

```q
q)L:(::; 1 ; 2 ; 3)
q)type L
0h
q).Q.s1 L[0]
"::"
q)L:(1; 2; 3; `a)
q)L[3]:4                              / now all longs → q converts it to a simple list
q)L
1 2 3 4
q)L[3]:`a                             / can't put the symbol back
'type
q)L:(::; 1 ; 2 ; 3; `a)               / with :: as a guard
q)L[4]:4
q)L[4]:`a                             / works
```

- The drawback: don't pass the `::` on to calculations that use the real data.

**Expressions inside lists**

```q
q)a:42
q)b:43
q)(a; b)
42 43
q)L1:1 2 3
q)L2:40 50
q)(L1; L2)
1 2 3
40 50
q)(count L1; sum L2)
3 90
q)a b                                 / no shorthand list of variables: this means "apply a to b"
': Bad file descriptor
```

### 3.5 Combining lists

**Join `,`**

```q
q)1 2 3,4 5
1 2 3 4 5
q)1,2 3 4                             / atoms are fine on either side
1 2 3 4
q)1 2 3,4
1 2 3 4
q)1 2 3,4.4 5.5                       / mixed types → general list
1
2
3
4.4
5.5
```

- **Idiom:** `(),x` or `x,()` makes sure `x` is a list. It wraps an atom and leaves a list unchanged. `enlist x` wouldn't work: it would **nest** a list that's already a list.

**Coalesce `^`**: the right item wins, unless it's null

```q
q)L1:10 0N 30
q)L2:100 200 0N
q)L1^L2
100 200 30
```

### 3.6 Lists as maps

A list is a **function from index → item**: `i → L[i]`. Indexing looks just like calling a function. Out-of-range indices map to null.

```
101 102 103 104          (`a; 123.45; 1b)         (1 2; 3 4)
0 → 101                  0 → `a                   0 → 1 2
1 → 102                  1 → 123.45               1 → 3 4
2 → 103                  2 → 1b
3 → 104
```

### 3.7 Nesting and depth

**Depth** = how many index steps it takes to reach atoms. An atom has depth 0, a simple list 1, a list of lists 2.

```q
q)L:(1;2;(100;200))
q)count L
3
q)L:(1;2;100 200)
q)L
1
2
100 200
q)L[0]
1
q)L[1]
2
q)L[2]
100 200
q)L2:((1;2;3);(`ab;`c))
q)count L2
2
q)L3:((1; 2h; 3j); ("a"; `bc`de); 1.23)
q)count L3
3
q)L3[1]
"a"
`bc`de
q)count L3[1]
2
q)L4:enlist 1 2 3 4
q)count L4
1
q)count L4[0]
4
q)m:((11; 12; 13; 14); (21; 22; 23; 24); (31; 32; 33; 34))
q)m
11 12 13 14
21 22 23 24
31 32 33 34
q)m[0]
11 12 13 14
q)m[1]
21 22 23 24
q)m[1][0]
21
```

### 3.8 Iterated indexing vs indexing at depth

```q
q)L:(1; (100; 200; (1000; 2000; 3000; 4000)))
q)L[0]
1
q)L[1]
100
200
1000 2000 3000 4000
q)L[1][2]                             / iterated: index the result again
1000 2000 3000 4000
q)L[1][2][0]
1000
q)L[1;2;0]                            / at depth: the same thing, one bracket with ;
1000
```

**Assignment only works with the at-depth form**

```q
q)L:(1; (100; 200; (1000 2000 3000 4000)))
q)L[1; 2; 0]: 999
q)L
1
(100;200;999 2000 3000 4000)
q)L[1][2][0]:42                       / the intermediate results are temporary
'assign
```

```q
q)m:((11; 12; 13; 14); (21; 22; 23; 24); (31; 32; 33; 34))
q)m[0][0]
11
q)m[0; 0]
11
q)m[0; 1]
12
q)m[1; 2]
23
```

- The `;` in `L[1;2;0]` are **not** a list of indices. With `,` or no separators, you'd be indexing the top level with a list.

**Reshape with `0N`**: q works out one dimension

```q
q)2 0N#til 10                         / 2 rows, columns calculated
0 1 2 3 4
5 6 7 8 9
q)0N 3#til 10                         / 3 per row, rows calculated; the last row may be short
0 1 2
3 4 5
6 7 8
,9
```

### 3.9 Indexing with lists

The result has the **same shape as the index**.

```q
q)L:100 200 300 400
q)L[0]
100
q)L[2]
300
q)L[0 2]
100 300
q)L[3 2 0 1]                          / any order
400 300 100 200
q)L[0 2 0]                            / repeats are fine
100 300 100
q)01101011b[0 2 4]
011b
q)"beeblebrox"[0 7 8]
"bro"
q)I:0 2
q)L[I]                                / indices held in a variable
100 300
q)L[(0 1; 2 3)]                       / nested index → nested result (all from the top level)
100 200
300 400
```

**Assignment with list indices**: processed left to right

```q
q)L:100 200 300 400
q)L[0]:100
q)L
100 200 300 400
q)L[1 2 3]:2000 3000 4000
q)L
100 2000 3000 4000
q)L[3 2 1]:999 888 777                / same as L[3]:999; L[2]:888; L[1]:777
q)L:100 200 300 400
q)L[0 1 0 3]:1000 2000 3000 4000      / repeated index → the rightmost assignment wins
q)L
3000 2000 300 4000
q)L:100 200 300 400
q)L[1 3]:999                          / an atom is extended to every index
q)L
100 999 300 999
```

**Juxtaposition**: brackets are optional

```q
q)L:100 200 300 400
q)L 0
100
q)L[2 1]
300 200
q)L 2 1
300 200
q)I:2 1
q)L I
300 200
q)L ::
100 200 300 400
```

**Find `?`**: the index of the first match (the inverse of indexing)

```q
q)1001 1002 1003?1002
1
q)1001 1002 1003?1004                 / not found → count (one past the end)
3
q)1001 1002 1003?1003 1001            / works on a list on the right
2 0
```

### 3.10 Elided (omitted) indices

An omitted index means **all** for that position.

```q
q)m:(1 2 3 4; 100 200 300 400; 1000 2000 3000 4000)
q)m
1    2    3    4
100  200  300  400
1000 2000 3000 4000
q)m[1;]                               / row 1
100 200 300 400
q)m[;3]                               / column 3
4 400 4000
q)m[1;]~m[1]
1b
```

**Three levels deep**

```q
q)L:((1 2 3;4 5 6 7);(`a`b`c`d;`z`y`x`;`0`1`2);("now";"is";"the"))
q)L
(1 2 3;4 5 6 7)
(`a`b`c`d;`z`y`x`;`0`1`2)
("now";"is";"the")
q)L[;1;]                              / item 1 of each top-level list
4 5 6 7
`z`y`x`
"is"
q)L[;;2]                              / item 2 at the second level
3 6
`c`x`2
"w e"
q)L[0 2;;0 1]                         / rows 0 and 2, items 0 and 1 of every inner list
(1 2;4 5)
("no";"is";"th")
```

- `"w e"`: `"is"` has no index 2, so it gives the char null `" "`.
- **Style:** keep the trailing `;`. Write `L[;1;]`, not `L[;1]`, and write `L[1]`, not `L[1;;]`.

### 3.11 Rectangular lists and matrices

A **rectangular list** is a list of lists that all have the same count. `flip` transposes it, physically copying the data.

```q
q)L:(1 2 3; (10 20; 100 200; 1000 2000))
q)L
1 2 3
10 20 100 200 1000 2000
q)L:(1 2 3; 10 20 30; 100 200 300)
q)flip L
1 10 100
2 20 200
3 30 300
q)M:flip L
q)L[1;2]
30
q)M[2;1]                              / flip swaps the first two index positions
30
```

**Matrices**: a vector is a dimension-1 matrix, and a matrix of dimension n is a list of same-size matrices of dimension n−1. A vector doesn't have to be numeric.

```q
q)v1:1 2 3
q)v2:98.60 99.72 100.34 101.93
q)v3:`so`long`and`thanks`for`all`the`fish
q)mm:((1 2;3 4;5 6);(10 20;30 40;50 60))   / a 2×3×2 matrix
q)mm                                  / the display doesn't show the structure well
1 2 3 4 5 6
10 20 30 40 50 60
q)mm[0]
1 2
3 4
5 6
q)mm[1]
10 20
30 40
50 60
q)m:(1 2; 10 20; 100 200; 1000 2000)
q)m 0 2                               / pick rows 0 and 2
1   2
100 200
```

- `m[i]` = row `i`, `m[;j]` = column `j`, and `m[i][j]` = `m[i;j]`.
- Stored **row by row**, so rows are fast and columns are slower. A **table** is the reverse: a collection of **columns**. That's why q-sql column operations are fast.

### 3.12 Useful list operations

```q
q)til 10
0 1 2 3 4 5 6 7 8 9
q)1+til 10
1 2 3 4 5 6 7 8 9 10
q)2*til 10
0 2 4 6 8 10 12 14 16 18
q)1+2*til 10
1 3 5 7 9 11 13 15 17 19
q)-5+4*til 3
-5 -1 3
q)distinct 1 2 3 2 3 4 6 4 3 5 6       / unique items, in order of first occurrence
1 2 3 4 6 5
q)where 101010b                       / indices of the 1s
0 2 4
q)L:10 20 30 40 50
q)L[where L>20]:42                    / update where a condition holds
q)L
10 20 42 42 42
q)group "i miss mississippi"          / item → the indices where it occurs
i| 0 3 8 11 14 17
 | 1 6
m| 2 7
s| 4 5 9 10 12 13
p| 15 16
```

- `f each til count x` is almost always **loop-style code**. Look for a vector version instead.

## 4. Operators

### 4.0 Operators and keywords are functions

- Built-in operators can have **symbol names** (`+`, `<=`) and can be used **infix** (`x+y`) or **prefix** (`+[x;y]`). Functions you write need alphanumeric names and are prefix only.
- Applying a function: `f[x]` or `f x` (one argument), `g[x;y]` or `x g y` (two arguments).
- An **atomic** function applies itself to each atom inside lists, however deeply nested.

```q
q)2+3                       / infix: read it as "add 3 to 2"
5
q)+[2;3]                    / functional notation
5
q)=[2;3]
0b
q)(2+)[3]                   / projection: (2+) is + with the left argument fixed
5
q)(2+)3
5
```

**Atomic extension**: works item by item, and lists must be the same length

```q
q)neg 1 2 3
-1 -2 -3
q)1 2 3+10 20 30
11 22 33
q)1 2 3+10 20 30 40
'length
q)neg (1 2 3; 4 5)                         / nested lists too
-1 -2 -3
-4 -5
q)(1 2 3; 4 5)+(100 200 300; 400 500)      / the shapes must conform
101 202 303
404 505
q)100+1 2 3                                / an atom extends to match the list
101 102 103
q)1 2 3+100
101 102 103
q)100+(1 2 3; 4 5)
101 102 103
104 105
q)(1 2 3; 4 5)+100
101 102 103
104 105
```

### 4.1 No operator precedence: evaluated right to left ("left of right")

`f g x` = `f(g(x))`. The right-most part is evaluated first.

```q
q)2*3+4                     / = 2*(3+4)
14
q)(2*3)+4
10
q)4+2*3                     / rearranging avoids the parentheses
10
q)(2+3)*3+4
35
```

- **The one rule for parentheses:** if the **left operand** of an operator is an expression, it must be in parentheses. Otherwise the operator only takes the item nearest to it.
- Don't put parentheses around everything "to be safe". Take five seconds and think about it.

### 4.2 Match `~`: identical in shape, type and value

`~` compares **values**, not memory locations, so two separate copies match. Java's `==` on objects compares references instead.

```q
q)42~40+2
1b
q)42~42h                    / different type
0b
q)42f~42.0
1b
q)42~`42
0b
q)`42~"42"                  / symbol vs string
0b
q)4 2~2 4                   / order matters
0b
q)42~(4 2;(1 0))
0b
q)(4 2)~(4;2*1)
1b
q)(())~enlist ()            / () vs a list containing ()
0b
q)(1; 2 3 4)~(1; (2; 3; 4))
1b
q)(1 2;3 4)~(1;2 3 4)       / different shape
0b
q)42~(42)                   / (42) is just the atom 42, not a list
1b
```

- Use `~` while learning to check that you have what you think you have.

### 4.3 Equality and relational operators: atomic, return booleans

**`=` and `<>`** compare the **value**, ignoring the type. Numbers, temporal values and chars can be compared with each other; symbols only with symbols.

```q
q)42=42i
1b
q)42=42.0
1b
q)42=0x42                   / 0x42 is 66
0b
q)42="*"                    / the char "*" has code 42
1b
q)2000.01.01=2000.01.01D00:00:00.000000000   / temporal: same point in time
1b
q)2015.01.01<2015.02m
1b
q)12:00:00=12:00:00.000
1b
q)`a="a"                    / symbol vs char
'type
q)42<>0x42                  / <> = not equal
1b
q)not 42=98.6               / what <> actually does
1b
q)r:1%3
q)2=r+r+r+r+r+r             / floats are compared with a tolerance
1b
```

**`not`**: "is it zero?" It works on any value with an underlying number (not symbols).

```q
q)not 0b
1b
q)not 1b
0b
q)not 42
0b
q)not 0
1b
q)not 0xff
0b
q)not 98.6
0b
q)not "*"
0b
q)not " "                   / a space is 32, not 0
0b
q)not "\000"                / the char with code 0
1b
q)not 2000.01.01            / 0 = midnight at 2000.01.01
1b
q)not 2014.01.01
0b
q)not 2000.01.01T00:00:00.000000000
1b
q)not 2000.01m
1b
q)not 00:00:00
1b
q)not 12:00:00.000000000
0b
```

**Ordering: `<` `<=` `>` `>=`**

```q
q)4<42
1b
q)4h>0x2a                   / 0x2a = 42
0b
q)-1.4142<99i
1b
q)2000.01.01<2000.01.01D00:00:00.000000001
1b
q)2015.01.01<2015.02m
1b
q)12:00:01>12:00:00.000
1b
q)"A"<"Z"                   / chars compare by ASCII code
1b
q)"a"<"Z"                   / lower case comes after upper case
0b
q)"A"<"O"
1b
q)"?"<"?"
0b
q)16 16#"c"$til 256         / the whole ASCII table as a 16×16 grid
q)`a<`b                     / symbols: alphabetical order
1b
q)`abc<`aba
0b
```

**On lists**: they return a boolean list

```q
q)2 1 3=1 2 3
001b
q)10 20 30<=30 20 10
110b
q)2=1 2 3
010b
q)"zaphod"="Arthur"
000100b
q)`a`b`a`d=`a`d`a`b
1010b
```

### 4.4 Arithmetic: `+` `-` `*` `%`

| Symbol | Name | Example |
|---|---|---|
| `+` | add | `42+67` |
| `-` | subtract | `42.0-5.3456` |
| `*` | multiply | `2h*3h` |
| `%` | divide (`/` is used for comments) | `42%6` |

```q
q)2+3
5
q)a:6
q)b:7
q)b-a
1
q)a*b
42
q)4%2                       / division ALWAYS returns a float
2f
q)6*3+4
42
```

**Type promotion**: booleans and bytes become int, and the result is the narrowest type that fits both

```q
q)1b+1b                     / not modulo 2
2i
q)42*1b
42
q)5i*0x2a
210i
q)6+7.0                     / any float → float
13f
q)1.0+1b
2f
q)6.0*7.0e
42f
```

**Overflow isn't trapped**: it wraps around

```q
q)9223372036854775806+4
-9223372036854775806
q)2*5223372036854775800
-8000000000000000016
q)-9223372036854775806-4
9223372036854775806
```

**There's no unary minus**. `-` only marks a negative literal, so use `neg`:

```q
q)-42
-42
q)a:42
q)-a
'-
q)neg a
-42
```

**On lists**

```q
q)1.0+10 20 30
11 21 31f
q)10 20 30%1 2 3
10 10 10f
q)100 200 300+1b
101 201 301
q)1+(100 200;1000 2000)
101 201
1001 2001
```

### 4.5 Greater `|` and Lesser `&`

`|` is max, which is the same as **or** for booleans. `&` is min, which is the same as **and** for booleans. They work on anything with an underlying number, but **not** symbols or GUIDs.

```q
q)42|43
43
q)98.6&101.9
98.6
q)0b|1b
1b
q)1b&0b
0b
q)42|0x2b                   / 0x2b = 43
43
q)"a"|"z"
"z"
q)`a|`z
'type
q)2|0 1 2 3 4               / a floor of 2
2 2 2 3 4
q)11010101b&01100101b       / bitwise and
01000101b
q)"zaphod"|"arthur"         / max of each pair of chars
"zrthur"
q)1b or 0b                  / readable aliases
1b
q)1b and 0b
0b
q)42 or 43
43
```

### 4.6 Amend `op:`: update in place (like `x += 2` in C or Java)

```q
q)x:42
q)x+:1
q)x
43
q)a:43
q)a-:1
q)a
42
q)a&:21                     / any operator works: a = a & 21
q)a
21
q)x                         / in a fresh session, x doesn't exist yet
'x
q)x+:42                     / amend still works on an unassigned variable
q)x
42
```

**With lists and indexing**

```q
q)L:100 200 300 400
q)L[1]+:99
q)L
100 299 300 400
q)L[1 3]-:1
q)L
100 298 300 399
q)L1:(1 2 3; 10 20 30)
q)L1[;2]+:100               / column 2 of every row
q)L1
1  2  103
10 20 130
q)L:1 2 3
q)L,:4                      / idiom: append in place
q)L
1 2 3 4
q)L,:100 200
q)L
1 2 3 4 100 200
q)L:1.1 2 2 3.3
q)L[1]+:100                 / +: promotes the type: fine
q)L,:100                    / ,: needs an exact type match (long into float)
'type
```

### 4.7 Exponentials: `sqrt` `exp` `log` `xexp` `xlog`

They return floats, or null when the result is undefined.

```q
q)sqrt 2
1.414214
q)sqrt 42.4
6.511528
q)sqrt 1b
1f
q)sqrt -2
0n
q)exp 1                     / e^x
2.718282
q)exp 4.2
66.68633
q)exp -12i
6.144212e-06
q)1e10                      / this e is scientific notation: ten billion
1e+10
q)log 1                     / natural log
0f
q)log 42.0
3.73767
q)log .0001
-9.21034
q)log -1
0n
q)2 xexp 5                  / x to the power y
32f
q)-2 xexp .5
0n
q)2 xlog 32                 / log of y in base x
5f
q)2 xlog -1
0n
```

- **Naming convention:** a unary function `f` often has a binary version `xf`, e.g. `exp` → `xexp`, `log` → `xlog`, and also `asc` → `xasc`, `bar` → `xbar`.

### 4.8 More numeric functions

**`div` (integer division, rounding down) and `mod` (remainder)**. The divisor should be positive.

```q
q)7 div 2
3
q)7 div 2.5
2
q)-7 div 2                  / rounds DOWN, not toward zero
-4
q)-7 div 2.5
-3
q)7 div -2                  / -4 in later versions
0N
q)3 4 5 div 2
1 2 2
q)7 div 2 3 4
3 2 1
q)3 4 5 div 2 3 4
1 1 1
q)7 mod 2
1
q)7 mod 2.5
2f
q)-7 mod 2                  / x - y*(x div y): always ≥ 0 for a positive y
1
q)-7 mod 2.5
0.5
q)7 mod -2                  / -1 in later versions
0N
q)3 4 5 mod 2
1 0 1
q)7 mod 2 3 4
1 1 3
q)3 4 5 mod 2 3 4
1 1 1
```

- **Gotcha:** `%` is **divide** in q, not modulus. Use `mod` for the remainder.

**`signum`**: 1i, -1i or 0i

```q
q)signum 42
1i
q)signum -42.0
-1i
q)signum 1b
1i
q)signum 0
0i
q)signum 1999.12.31         / temporal values use their underlying count (-1)
-1i
q)signum 12:00:00.000000000
1i
```

**`reciprocal`**: 1 divided by x

```q
q)reciprocal 0.02380952
42.00001
q)reciprocal 0.0
0w
q)reciprocal -0.0
-0w
```

**`floor` and `ceiling`**: return a long

```q
q)floor 4.2
4
q)floor 4
4
q)floor -4.2
-5
q)x:4.242
q)0.01*floor 100*x          / truncate to 2 decimal places
4.24
q)ceiling 4.2
5
q)ceiling 4
4
q)ceiling -4.2
-4
q)floor 4h                  / old versions only; newer versions accept shorts
'type
```

**`abs`**

```q
q)abs 42
42
q)abs -42
42
q)abs 1b                    / booleans become int
1i
```

### 4.9 Temporal values: integer counts underneath, with no time zones

```q
q)`int$1999.12.31
-1i
q)`int$2013.01m
156i
q)`int$12:00:00.123
43200123i
q)`long$12:00:00.123456789
43200123456789
```

**Comparing across types**: q converts to the finest unit first

```q
q)2000.01.02=2000.01.02D00:00:00.000000000
1b
q)`int$2000.01.02           / the raw counts differ...
1i
q)`long$2000.01.02D02:00:00.000000000
93600000000000
q)`timestamp$2001.01.02     / ...so q converts with a cast, then compares
2001.01.02D00:00:00.000000000
q)2000.01.01<2000.01.01D12:00:00.000000000
1b
```

**Arithmetic**

```q
q)2000.01.01=0              / against numbers: uses the underlying count
1b
q)12:00:00=12*60*60
1b
q)1999.12.31<0
1b
q)2014.12.31+1              / temporal + integer → same temporal type
2015.01.01
q)2015.01.01+til 31         / every day in January
2015.01.01 2015.01.02 .. 2015.01.31
q)12:00:00+1
12:00:01
q)12:00:00+01:00:00         / the right side is treated as a duration
13:00:00
q)2015.01.01+12:00:00.000000000   / date + timespan → timestamp
2015.01.01D12:00:00.000000000
q)2001.01.01-2000.01.01     / day-based types: difference = int count
366i
q)2015.06m-2015.01m
5i
q)2015.01.01D00:00:00.000000000-2014.01.01D00:00:00.000000000
365D00:00:00.000000000      / types with a time part: difference = a span
q)12:00:00-11:00:00
01:00:00
q)12:00-11:00
01:00
```

### 4.10 Infinities and nulls in operations

- Float infinities and nulls behave **correctly in maths** (IEEE).
- Integer infinities behave correctly in **comparisons** only. In arithmetic they act like their bit patterns (`0W` = the largest long).
- An infinity equals only itself. **All nulls are equal** (`=`), but nulls of different types **don't match** (`~`).

| Value | Bits |
|---|---|
| `0Wh` | `0111111111111111b` |
| `-0Wh` | `1000000000000001b` |
| `0Wi` | `0` followed by 31 `1`s |
| `0W` | `0` followed by 63 `1`s |

```q
q)(0%0)=0%0                 / NaN equals NaN (unlike C)
1b
q)not 0W                    / not = "is it 0?" → no for every infinity and null
0b
q)not -0w
0b
q)not 0N
0b
q)neg 0W                    / neg flips infinities...
-0W
q)neg -0w
0w
q)neg 0N                    / ...but leaves nulls alone
0N
```

**Ordering:** null < −infinity < normal values < +infinity. Nulls of different types can't be compared (any comparison gives `0b`). Positive infinities by width: short < int < long < real < float.

```q
q)42<0W
1b
q)-0w<42.0
1b
q)-0w<1901.01.01
1b
q)-0w<0w
1b
q)0W<0w                     / long infinity < float infinity
1b
q)-0w<0W
1b
q)-10000000<0N              / null is the smallest
0b
q)0N<42i
1b
q)0n<-0w
1b
q)`a<`                      / the null symbol is less than any symbol
0b
q)42|0W
0W
q)-42&0N
0N
q)0w|0n
0w
q)-0w&0n
0n
q)0n|0N                     / 0N is promoted to float null
0n
q)0Wi&0W                    / the int infinity becomes an ordinary long, the largest int value
2147483647
```

### 4.11 Alias `::`: a lazy, cached ("memoized") expression

`b::expr` (outside a function) stores the **expression**, not its value. It's evaluated when you read `b`, and only re-evaluated if one of its variables has changed. It's like a spreadsheet formula.

```q
q)a:42
q)b::a                      / alias: follows a
q)c:a                       / ordinary assignment: a copy of the value now
q)a:43
q)b
43
q)c
42
q)w::(x*x)+y*y
q)x:3
q)y:4
q)w
25
q)y:5
q)w
34
```

**`0N!x`**: prints `x` and returns it unchanged. Useful for seeing **when** something is evaluated.

```q
q)w::(0N!x*x)+y*y
q)x:3
q)y:4
q)w                         / first read → evaluated (prints 9)
9
25
q)w                         / nothing changed → cached result, nothing printed
25
q)y:6
q)w                         / y changed → evaluated again
9
45
```

**Alias vs function**

```q
q)fu:{(x*x)+y*y}
q)fu[3;4]
25
```

- A function gets its arguments when you call it, and it **recalculates every time**.
- An alias uses whatever the variables hold **when it's read**, and it **caches** the result.

**Dependencies: `.z.b`** (also `\b`)

```q
q)w::(x*x)+y*y
q).z.b                      / each variable → the aliases that depend on it
x| w
y| w
q)u::w*w                    / an alias of an alias → a chain
q).z.b
x| w
y| w
w| u
q)x:3
q)y:4
q)u
625
q)x::u                      / a circular dependency is detected
q)x
'loop
```

**Views**: an alias defined by a query

```q
q)t:([]c1:`a`b`c`a;c2:20 15 10 20;c3:99.5 99.45 99.42 99.4)
q)v::select sym:c1,px:c3 from t where c1=`a
q)v
sym px
--------
a   99.5
a   99.4
q)update c3:42.0 from `t where c1=`a       / `t (with a backtick) = update t in place
`t
q)v                                        / the view picks up the change
sym px
------
a   42
a   42
q).z.b
t| v
```

- You can build complex dependency graphs this way, and **unmaintainable code** just as easily.

## 5. Dictionaries

A dictionary maps a **list of keys** to a **list of values** of the same count, `keys!values`. Its type is `99h`. It's stored as two lists, like a Python `dict` but **ordered**.

### 5.1 Basics

```q
q)10 20 30!1.1 2.2 3.3
10| 1.1
20| 2.2
30| 3.3
q)`a`b`c!100 200 300
a| 100
b| 200
c| 300
q)(`Arthur`Dent; `Zaphod`Beeblebrox; `Ford`Prefect)! 100 42 150    / keys can be lists
Arthur Dent      | 100
Zaphod Beeblebrox| 42
Ford Prefect     | 150
q)1001 1002 1003!(`Arthur`Dent; `Zaphod`Beeblebrox; `Ford`Prefect)
1001| Arthur Dent
1002| Zaphod Beeblebrox
1003| Ford Prefect
q)d:`a`b`c!100 200 300
q)key d
`a`b`c
q)value d
100 200 300
q)count d
3
q)(`u#`a`b`c)!10 20 30       / `u# = unique keys → a hash table, so faster lookup
a| 10
b| 20
c| 30
q)(`a`b`c!10 20 30)~`a`c`b!10 30 20   / order matters
0b
```

- Uniqueness isn't enforced, but lookup only ever sees the **first** occurrence of a key.

**Empty and singleton dictionaries**

```q
q)()!()                              / general empty (prints nothing)
q)(`symbol$())!`float$()             / typed empty
q)(enlist `x)!enlist 42              / singleton: enlist both sides
x| 42
q)`x!42                              / NOT a dictionary (it's an enumeration value)
`x!42i
```

**Lookup**: like indexing

```q
q)d:`a`b`c!10 20 30
q)d[`a]
10
q)d `b
20
q)d[`x]                              / missing key → null of the first value's type
0N
q)d[`a`c]                            / a list of keys → a list of values
10 30
q)ks:`a`c
q)d ks
10 30
```

**Reverse lookup with `?`**: value → its first key

```q
q)10 20 30 10 40?10                  / on a list: the index
0
q)d:`a`b`c`a!10 20 30 10
q)d?10
`a
q)d?40                               / not found → null of the key type
`
```

**Dictionary vs list**

```q
q)L:10 20 30
q)d:0 1 2!10 20 30
q)d 0                                / behaves like L 0
10
q)d 1 2
20 30
q)d~L
0b
```

- Unlike a list, a dictionary can be **extended by assignment**, which makes it useful as a sparse list.

**Duplicate keys and values**

```q
q)ddup:`a`b`a`c!10 20 30 20
q)ddup[`a]                           / the first `a only
10
q)ddup?30
`a
q)ddup?20                            / the first key with value 20
`b
q)where ddup=20                      / ALL keys with value 20
`b`c
```

**Non-simple keys and values**

```q
q)d:(`a`b; `c`d`e; enlist `f)!10 20 30
q)d `f
30
q)d?20
`c`d`e
q)d:`a`b`c!(10 20; 30 40 50; enlist 60)
q)d `b
30 40 50
q)d?30 40 50
`b
q)d?enlist 60
`c
q)dwhackey:(1 2; 3 4 5; 6; 7 8)!10 20 30 40      / atom 6 has a different shape
q)dwhackey 1 2
10
q)dwhackey 6                         / lookup fails at the first item with a different shape
0N
q)dwhackval:10 20 30 40!(1 2; 3 4 5; 6; 7 8)
q)dwhackval?3 4 5
20
q)dwhackval?6
0N
```

### 5.2 Operations on dictionaries

**Amend and upsert**: `d[k]:v` updates the key if it exists, and **inserts** it if not ("upsert")

```q
q)d:`a`b`c!10 20 30
q)d[`b]:42                           / update
q)d[`x]:100                          / insert
q)d
a| 10
b| 42
c| 30
x| 100
```

- Tables and keyed tables are dictionaries, so **upsert** behaviour runs all through kdb+.

**Sub-dictionary with `#`**

```q
q)d:`a`b`c!10 20 30
q)d `a`c                             / lookup → values only
10 30
q)`a`c#d                             / take → keys and values
a| 10
c| 30
q)(enlist `c)#d
c| 30
q)ddup:`a`b`a`c!10 20 30 20
q)`a`c#ddup                          / duplicates: only the first is taken
a| 10
c| 20
q)dns:(`arthur`dent; `ford`prefect; `zaphod`beebelbrox)!100 150 42
q)(`arthur`dent; `zaphod`beebelbrox)#dns
arthur dent      | 100
zaphod beebelbrox| 42
```

**Removing entries with `_`** (or `cut`)

```q
q)d:`a`b`c!10 20 30
q)`a`c _ d
b| 20
q)(enlist `b) _ d
a| 10
c| 30
q)d:`a`b`c`a!10 20 30 40
q)`a`c _ d                           / removes ALL occurrences
b| 20
q)`x`a _ d                           / a missing key is ignored
b| 20
c| 30
q)d:`a`b`c!10 20 30
q)`a`b`c _ d                         / everything removed → a typed empty dictionary
q).Q.s1 `a`b`c _ d
"(`symbol$())!`long$()"
q)`a`c cut d                         / cut = the same thing
b| 20
q)d _ `b                             / dict on the left, one key on the right (rarely used)
a| 10
c| 30
```

- **Gotcha:** put a space before `_` when its left side is a variable. `_` is allowed in names, so `x_d` would be read as one name.

**Functions apply to the values**

```q
q)d:`a`b`c!10 20 30
q)neg d
a| -10
b| -20
c| -30
q)2*d
a| 20
b| 40
c| 60
q)d=20
a| 0
b| 1
c| 0
q)f:{x*x}
q)f d
a| 100
b| 400
c| 900
q)d1:`a`b`c!1 2 3
q)d2:`a`b`c!10 20 30
q)d1+d2                              / same keys → value with value
a| 11
b| 22
c| 33
q)d2:`b`c`d!20 30 40
q)d1+d2                              / different keys → union of keys; unmatched values carried over
a| 1
b| 22
c| 33
d| 40
```

**Join `,`**: the right side wins on common keys (this is upsert)

```q
q)d1:`a`b`c!10 20 30
q)d2:`x`y!40 50
q)d1,d2
a| 10
b| 20
c| 30
x| 40
y| 50
q)d2:`a`b`c!100 200 300
q)d1,d2
a| 100
b| 200
c| 300
q)d2:`c`d!300 400
q)d1,d2                              / the same as d1[`c]:300; d1[`d]:400
a| 10
b| 20
c| 300
d| 400
q)d2,d1                              / not commutative: order matters
c| 30
d| 400
a| 10
b| 20
```

**Coalesce `^`**: like `,`, but a null on the right doesn't overwrite

```q
q)d1:`a`b`c!10 0N 30
q)d2:`b`c`d!200 0N 400
q)d1^d2
a| 10
b| 200
c| 30
d| 400
```

**Arithmetic and comparisons**

```q
q)d1:`a`b`c!10 20 30
q)d2:`b`c`d!200 300 400
q)d1+d2
a| 10
b| 220
c| 330
d| 400
q)(`a`b`c!10 20 30)=`b`c`d!20 300 400     / missing keys → compared with null
a| 0
b| 1
c| 0
d| 0
q)(`a`b`c!0N 20 30)=`b`c`d!20 300 0N      / null vs a missing key → 1b (all nulls are equal)
a| 1
b| 1
c| 0
d| 1
q)(`a`b`c!10 20 30)<`b`c`d!20 300 400
a| 0
b| 0
c| 1
d| 1
```

### 5.3 Column dictionaries: the basis of tables

Symbol keys → same-length lists (the columns): `` `c1...`cn!(v1;...;vn) ``.

```q
q)`c1`c2!(`a`b`c; 10 20 30)
c1| a b c
c2| 10 20 30
q)travelers:`name`iq!(`Dent`Beeblebrox`Prefect;42 98 126)
q)travelers
name| Dent Beeblebrox Prefect
iq  | 42   98         126
q)travelers[`name]                   / a column
`Dent`Beeblebrox`Prefect
q)travelers[`name][1]
`Beeblebrox
q)travelers[`iq][2]
126
q)travelers[`name; 1]                / at depth: [column; row]
`Beeblebrox
q)travelers[`iq; 2]
126
q)travelers[; 2]                     / one row across every column → a dictionary
name| `Prefect
iq  | 126
```

- The indexing is **backwards** (column first, then row). `flip` fixes that.

**One column**: enlist both sides

```q
q)dc1:(enlist `c)!enlist 10 20 30
q)dc1
c| 10 20 30
q)`c!1 2 3                           / not a valid (column) dictionary
```

### 5.4 Flipping a column dictionary → a table

`flip` on a nested list swaps the two index positions (and copies the data):

```q
q)L:(10 20 30; 100 200 300)
q)flip L
10 100
20 200
30 300
q)M:flip L
q)L[0;1]
20
q)M[1;0]
20
```

`flip` on a column dictionary gives a **table**, indexed as `[row; column]`:

```q
q)dc:`c1`c2!(`a`b`c; 10 20 30)
q)t:flip dc
q)t
c1 c2
-----
a  10
b  20
c  30
q)dc[`c1; 0]                         / dict: [column; row]
`a
q)t[0; `c1]                          / table: [row; column]
`a
q)t[1; `c1]
`b
q)t[2; `c1]
`c
q)dc[`c1;]
`a`b`c
q)t[;`c1]                            / a whole column
`a`b`c
q)dc[; 0]
c1| `a
c2| 10
q)t[0;]                              / a whole row → a dictionary
c1| `a
c2| 10
q)dc[`c2; 1]
20
q)t[1; `c2]                          / one field
20
q)t[0]                               / a table is a list of row dictionaries
c1| `a
c2| 10
q)t[1]
c1| `b
c2| 20
q)t[2]
c1| `c
c2| 30
q)dc~flip flip dc
1b
q)dc~flip t                          / flipping a table gives back the column dictionary
1b
```

- Flipping a column dictionary **doesn't move any data**. A table is still stored by column, and only the order of the index positions is swapped. That's why column operations on tables are fast.

## 6. Functions

A function is `{[params] e1; e2; ...}`. The parameters are optional and untyped, and the **last expression is the return value**. A function is a **value** like any other, and it's anonymous until you assign it to a name. Because a function can change globals, q isn't a pure functional language.

### 6.1.1 Function Definition

```q
q){[x] x*x}                 / definition only: the console echoes it
{[x] x*x}
q){[x] x*x}[3]
9
q)f:{[x] x*x}               / assign it to a name
q)f[3]
9
```

### 6.1.2 Notation and Terminology

```q
q)a:2*3;6*7                 / ; separates statements: left to right, the last one is shown
42
q)a
6
q){[] 42}                   / nullary (no parameters): pure, a constant
{[] 42}
q){[] a*a}                  / nullary, impure: reads the global a
{[] a*a}
q){[x] x*x}
q){[x;y] a:x*x; b:y*y; r:a+b; r}
q){[x] :x*x}                / :x returns early (unnecessary here, and discouraged)
q){[x] a:1; :x*x; b:3}      / b:3 is dead code
```

- Statements **across** `;` run left to right. **Inside** a statement, evaluation is right to left.
- `;` is a **separator, not a terminator**. A trailing `;` returns nothing.
- **Valence** (also called rank) is the number of parameters. The maximum is **8**; pass a list or dictionary if you need more.
- Keep functions short: refactor anything over about 20 statements.
- q is **not ambivalent**: a function never changes behaviour based on how many arguments it gets (that's why `neg` and `-` are separate). It does change behaviour based on type, sign and shape.

### 6.1.3 Function Application

```q
q){[x] x*x}[3]
9
q)f:{[x] x*x}
q)f[4]
16
q){[x;y] x+y}[3;4]
7
q)g:{[x;y] x+y}
q)g[3;4]
7
q)f[0N!3+1]                 / strict: the argument is evaluated first (0N! prints it)
4
16
q){[x] x*x}[3;4]            / too many arguments
'rank
q)const42:{[] 42}
q)const42[]
42
q)const42[98.6]             / a nullary function ignores its argument
42
```

- Too **many** arguments gives `'rank`. Too **few** gives a projection (6.4).

### 6.1.4 Functions with No Return Value

```q
q)fvoid:{[x] `a set x;}     / trailing ; = "void"
q)fvoid 42
q)
q).Q.s1 fvoid 42            / it really returns the nil item
"::"
```

- The beginner bug is ending **every** line with `;` (as in Java), so the function returns `::`.

### 6.1.5 Prefix Syntax (no brackets, unary only)

```q
q){[x] 2*x} 42
84
q)f:{[x] x*x}
q)f 5
25
```

### 6.1.6 Application of a Name

```q
q)f:{x*x}
q)f[5]
25
q)`f[5]                     / call the global by its symbol
25
q)`f 5
25
q).my.name.space.f:{2*x}
q)`.my.name.space.f[5]
10
```

- This works because globals are stored as name → value in a dictionary. It **doesn't work for locals**.
- It's like Python's `globals()["f"](5)`. It's used in IPC (``h (`f;6;7)``) and in callbacks.

### 6.1.7 Implicit Parameters `x` `y` `z`

```q
{[x] x*x}     ≡  {x*x}
{[x;y] x+y}   ≡  {x+y}
q)g:{x+z}                   / uses z, so valence is 3
q)g[1;2]                    / still waiting for the 3rd argument: a projection
{x+z}[1;2]
q)g[1;2;3]                  / y is required but ignored
4
q)evil:{[y;z;x] ...}        / don't do this!
```

### 6.1.8 Anonymous Functions and Lambdas (dynamic dispatch)

```q
q)powers:({1}; {x}; {x*x}; {x*x*x})
q)selected:2
q)powers[selected]
{x*x}
```

### 6.1.9 The Identity Function `::`

```q
q)::[42]
42
q)::[`a`b`c]
`a`b`c
q):: 42                     / error: a bare :: can't be used prefix
'
q)(::) 42
42
```

### 6.1.10 Functions Are Data

```q
q)(1; 98.6; {x*x})
1
98.6
{x*x}
q)f:{x*x}
q)(f; neg)
{x*x}
-:                          / neg displays as -: (unary minus)
q)(f; neg)[0]
{x*x}
q)(f; neg)[1; 5]            / item 1 is neg, then neg 5
-5
q)apply:{x y}               / higher-order: x is a function, applied to y
q)sq:{x*x}
q)apply[sq; 5]
25
```

### 6.2 Call-by-Name

```q
q)a:42
q)get `a                    / pass the NAME of a global
42
q)`a set 43
`a                          / call-by-name functions return the name, so they chain
q)a
43
```

- Call-by-value copies the data. Call-by-name avoids the copy for big data.
- `` `a `` (backtick) is a return value. `'a` (single quote) is an **error**.

### 6.3.1 Local and Global Variables

```q
q)f:{a:42; a+x}             / a is local (max 24 locals)
q)f:{[p1] a:42; helper:{[p2] a*p2}; helper p1}
q)f 5                       / NO lexical scoping: helper can't see a
{[p2] a*p2}
'a
q)f:{[p1] a:42; helper:{[a; p2] a*p2}[a;]; helper p1}   / fix: pass a in with a projection
q)f 5
210
q)b:7
q)f:{b*x}                   / globals are visible inside (max 32 per function)
q)f[6]
42
```

- Locals exist only while the function runs. There are no static locals, they can't be used with call-by-name, and there are **no closures**, unlike Python and JavaScript.

### 6.3.2 Assigning Globals Inside a Function

```q
q)b:6
q)f:{b::7; x*b}             / :: assigns the global...
q)f[6]
42
q)b
7
q)b:6
q)f:{b:42; b::x; b}         / ...unless a local with the same name exists
q)f[98]
98
q)b
6                           / the global is untouched
q)a:42
q)f:{a:98.6; `a set x}      / use set: it always assigns the global
q)f 43
`a
q)a
43
```

### 6.4.1 Function Projection (partial application)

```q
q)add:{x+y}
q)add[42;]                  / leave a slot empty
{x+y}[42;]
q)add[42;][3]
45
q)g:add[42;]
q)g[3]
45
q)add3:{x+y+z}
q)add3[2][3][4]             / currying
9
q)mystery:f[2]              / bad style: is f unary? keep the ;  →  f[2;;]
q){x+y}[42;][3]
45
q){x+y}[42;] 3
45
q)f:{x-y}
q)g:f[42;]
q)g
{x-y}[42;]
q)g[6]
36
q)f:{x+y}                   / redefine f...
q)g
{x-y}[42;]                  / ...the projection keeps the OLD body
q)g[6]
36
```

- This is like Python's `functools.partial`.

### 6.4.2 Operator Projection

```q
q)(7*) 6                    / fix the LEFT operand inside parentheses
42
q)-[;42] 98                 / fix the right operand: use prefix form (-42 would just be a number)
56
q)(7*)6
42
q)-[;42]98
56
```

### 6.4.3 Multiple Projections

```q
q){x+y+z}[1;;3]
{x+y+z}[1;;3]
q){x+y+z}[1;;3] 2
6
q){x+y+z}[1;;]
{x+y+z}[1;;]
q){x+y+z}[1;;][2;3]
6
q){x+y+z}[1;;][;3]
{x+y+z}[1;;][;3]
q){x+y+z}[1;;][;3] 2
6
q){x+y+z}[;;3][1;]          / any order
{x+y+z}[;;3][1;]
q){x+y+z}[;;3][1;] 2
6
```

### 6.5 Everything Is a Map

A list, a dictionary and a function all map input → output, so they use the **same syntax**.

```q
q)L:0 1 4 9 16 25 36
q)f:{x*x}
q)L[2]
4
q)L 2
4
q)f[2]
4
q)f 2
4
q)L:10 20 30 40 50          / 6.5.2: a list in gives a list out
q)L[2 5]
30 0N
q)I:2 5
q)L I
30 0N
q)d:`a`b`c!10 20 30
q)ks:`a`c
q)d ks
10 30
q)f[2 5]
4 25
q)f I
4 25
q)a:(1 2 3; 100 200)        / 6.5.3: indexing at depth = a multi-argument map
q)a[1;0]                    / first index goes down, second goes across
100
q)d:`a`b!(1 2 3; 100 200)
q)d[`a;1]
2
q)m:(10 20 30; 100 200 300) / 6.5.4: an elided index = a projection
q)m[1;2]
300
q)L:m[;2]
q)L
30 300
q)L[1]
300
q)10 20 30 40[100]          / 6.5.5: out of bounds → null (no exception)
0N
q)`a`b`c[-1]
`
q)(1.1; 1; `1)[3]           / null of the first item's type
0n
q)d:`a`b`c!10 20 30
q)d[`x]                     / missing key → null (Python: KeyError)
0N
```

### 6.6 Atomic Functions

An atomic function goes down to the atoms and applies there. There's no loop, and **the output has the same shape as the input**.

```q
q)neg 10
-10
q)neg 10 20 30
-10 -20 -30
q)neg (10 20 30; 40 50)
-10 -20 -30
-40 -50
q)neg `a`b`c!10 20 30
a| -10
b| -20
c| -30
q)neg `a`b`c!(10 20; 30 40 50; 60)
a| -10 -20
b| -30 -40 -50
c| -60
q)10 20 30?10               / ? is atomic only on the RIGHT
0
q)10 20 30?10 20 30 40 50
0 1 2 3 3                   / not found = count
q)(enlist 10)?10
0
q)10 20?10
0
q)10 20 30 40 50?10
0
q)1+10                      / arithmetic is atomic on both sides: 4 cases
11
q)1+10 20 30
11 21 31
q)1 2 3+10
11 12 13
q)1 2 3+10 20 30            / like zip; lengths must match
11 22 33
q)f:{(x*x)+(2*x)-1}         / 6.6.3: atomic composed with atomic = atomic
q)f 0
-1
q)f til 10
-1 2 7 14 23 34 47 62 79 98
q)pyth:{sqrt (x*x)+y*y}
q)pyth[1; 1]
1.414214
q)pyth[1; 1 2 3]
1.414214 2.236068 3.162278
q)pyth[1 2 3; 1 2 3]
1.414214 2.828427 4.242641
```

- `pyth` is √(x²+y²). It's built only from atomic pieces (`*`, `+`, `sqrt`), so it vectorises for free: atom+atom, atom+list (the atom is extended) and list+list (pairwise). It's like numpy, with no loop.
- `(x*x)` needs parentheses. Without them, right-to-left evaluation reads it as `x*(x+y*y)`.

### 6.7 Iterators

| Iterator | Name | Similar to |
|---|---|---|
| `each` | Each (unary) | `map` |
| `'` | Each (binary) | `zip` + map |
| `\:` | Each Left | loop over the left argument |
| `/:` | Each Right | loop over the right argument |
| `/` | Over | `reduce`, `for`, `while` |
| `\` | Scan | running reduce (`itertools.accumulate`) |
| `':` | Each Prior | each item with its previous item |

### 6.7.1 Unary `each`

```q
q)neg (1 2 3; 4 5)
-1 -2 -3
-4 -5
q)count 10 20 30            / aggregate: top level only
3
q)count (10 20 30; 40 50)
2
q)count each (10 20 30; 40 50)
3 2
q)each[count] (10 20 30; 40 50)
3 2
q)(count each) each ((1 2 3; 3 4); (100 200; 300 400 500))   / one level deeper
3 2
2 3
q)each[each[count]] ((1 2 3; 3 4); (100 200; 300 400 500))
3 2
2 3
q)count (1 2 3; 10 20 30)
2
q)count each (1 2 3; 10 20 30)
3 3
q)(count each) each (1 2 3; 10 20 30)
1 1 1
1 1 1
q)reverse "live"
"evil"
q)reverse ("life"; "the"; "universe"; "and"; "everything")
"everything"
"and"
"universe"
"the"
"life"
q)reverse each ("life"; "the"; "universe"; "and"; "everything")
"efil"
"eht"
"esrevinu"
"dna"
"gnihtyreve"
q)neg each (1 2 3; 4 5)     / works, but each isn't needed with an atomic function
-1 -2 -3
-4 -5
q)enlist each 1001 1002 1004 1003    / vector → n×1 matrix
1001
1002
1004
1003
q)flip enlist 1001 1002 1004 1003    / same, faster for big lists
1001
1002
1004
1003
```

### 6.7.2 Each `'` (pairwise, zip)

```q
q)1 2 3+10 20 30
11 22 33
q)"abc","de"
"abcde"
q)("abc"; "uv"),'("de"; "xyz")
"abcde"
"uvxyz"
q)3,'4
3 4
q)("abc"; "uv"),'("de"; "xyz"; "uhoh")
'length
q)1,'10 20 30               / an atom is extended to match the list
1 10
1 20
1 30
q)1 2 3,'10
1 10
2 10
3 10
q)2#'("abcde"; "fgh"; "ijklm")
"ab"
"fg"
"ij"
q),'[("abc"; "uv"); ("de"; "xyz")]
"abcde"
"uvxyz"
q)L1:(enlist `a; `b)
q)L2:1 2
q)L1,'L2                    / loses the enlist!
`a 1
`b 2
q)flip (L1; L2)             / a reliable way to make pairs
,`a 1
`b 2
q)t1:([] c1:1 2 3)
q)t2:([] c2:`a`b`c)
q)t1,'t2                    / side-by-side join of tables
c1 c2
-----
1  a
2  b
3  c
```

### 6.7.3 Each Left `\:` and 6.7.4 Each Right `/:`

```q
q)1 2 3+10
11 12 13
q)("abc"; "de"; enlist "f") ,\: ">"    / each LEFT item with the whole right argument
"abc>"
"de>"
"f>"
q)10+1 2 3
11 12 13
q)"</" ,/: ("abc"; "de"; enlist "f")   / the whole left argument with each RIGHT item
"</abc"
"</de"
"</f"
q)"</",/:("abc"; "de"; enlist "f"),\:">"
"</abc>"
"</de>"
"</f>"
```

- **Memory trick:** `\:` leans left, so it loops over the left argument. `/:` leans right, so it loops over the right argument.

### 6.7.5 Cross Product

```q
q)1 2 3,/:\:10 20
1 10 1 20
2 10 2 20
3 10 3 20
q)raze 1 2 3,/:\:10 20
1 10
1 20
2 10
2 20
3 10
3 20
q)1 2 3 cross 10 20         / built-in (Python: itertools.product)
1 10
1 20
2 10
2 20
3 10
3 20
q)raze 1 2 3,\:/:10 20      / swap the iterators: the transposed order
1 10
2 10
3 10
1 20
2 20
3 20
```

### 6.7.6 Over `/` for Accumulation (fold / reduce)

```q
q)0 +/ 1 2 3 4 5 6 7 8 9 10        / left = initial accumulator; no space before /
55
q)addi:{0N!(x;y); x+y}             / x = accumulator, y = next item
q)0 addi/ 1 2 3 4 5
0 1
1 2
3 3
6 4
10 5
15
q)(+/) 1 2 3 4 5 6 7 8 9 10        / unary form: the first item is the accumulator
55
q)+/[0; 1 2 3 4 5 6 7 8 9 10]
55
q)+/[1 2 3 4 5 6 7 8 9 10]
55
q)(*/) 1 2 3 4 5 6 7 8 9 10        / prd
3628800
q)(|/) 7 8 4 3 10 2 1 9 5 6        / max
10
q)(&/) 7 8 4 3 10 2 1 9 5 6        / min
1
q)(|/) `long$()                    / empty list → the identity of max
-0W
q)(|/) `float$()
-0w
q)(,/)((1 2 3; 4 5); (100 200; 300 400 500))   / ,/ = raze (removes one level)
1 2 3
4 5
100 200
300 400 500
q)raze ((1 2 3; 4 5); (100 200; 300 400 500))
1 2 3
4 5
100 200
300 400 500
q)f:{2*x+y}                        / your own function works too
q)100 f/ 1 2 3 4 5 6 7 8 9 10
106472
q)(f/) 1 2 3 4 5 6 7 8 9 10
3560
```

- `+/` is `sum`, `*/` is `prd`, `|/` is `max` and `&/` is `min`.

### 6.7.7 More Over: Iteration (unary f)

```q
q)fib:{x,sum -2#x}
q)10 fib/ 1 1                      / n f/ x: run n times (for loop)
1 1 2 3 5 8 13 21 34 55 89 144
q)fib/[10; 1 1]
1 1 2 3 5 8 13 21 34 55 89 144
q)f:{-2+x*x}                       / f/ x: run until it converges (Newton for √2)
q)secant:{[f;x;e] (f[x+e]-f x-e)%2*e}
q){x-f[x]%secant[f; x; 1e-6]}/[1.5]
1.414214
q)newtcycle:{[xn] xn-((xn*xn*xn)+(-2*xn)+2)%-2+3*xn*xn}
q)newtcycle/[0.0]                  / stops when it gets back to the start value (a cycle)
1f
q)newtcycle/[0]                    / DON'T: 0 vs 0f don't match (~) → infinite loop
q)fib/[{1000>last x}; 1 1]         / pred f/ x: while loop
1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597
```

### 6.7.8 Scan `\` (running Over)

```q
q)0+\1 2 3 4 5 6 7 8 9 10
1 3 6 10 15 21 28 36 45 55
q)(*\)1 2 3 4 5 6 7 8 9 10
1 2 6 24 120 720 5040 40320 362880 3628800
q)(|\)7 8 4 3 10 2 1 9 5 6         / running max
7 8 8 8 10 10 10 10 10 10
q)(&\)7 8 4 3 10 2 1 9 5 6         / running min
7 7 4 3 3 2 1 1 1 1
q)100 f\1 2 3 4 5 6 7 8 9 10       / f:{2*x+y}
202 408 822 1652 3314 6640 13294 26604 53226 106472
q)(f\)1 2 3 4 5 6 7 8 9 10
1 6 18 44 98 208 430 876 1770 3560
q)\P 0                             / full float precision, to watch convergence
```

- All the Over variants (n times, converge, while) work with Scan too.

### 6.7.9 Each Prior `':`

```q
q)100 -': 100 99 101 102 101       / current item (left) op previous item (right)
0 -1 2 1 -1
q)(-':)100 99 101 102 101          / unary: the first item comes through unchanged
100 -1 2 1 -1
q)deltas 100 99 101 102 101
100 -1 2 1 -1
q)(%':)100 99 101 102 101
100 0.99 1.020202 1.009901 0.9901961
q)ratios 100 99 101 102 101
100 0.99 1.020202 1.009901 0.9901961
q)sums deltas 100 99 101 102 101   / sums and deltas are inverses
100 99 101 102 101
q)deltas sums 100 99 101 102 101
100 99 101 102 101
q)deltas0:{first[x] -': x}         / for price changes: start at 0
q)deltas0 100 99 101 102 101
0 -1 2 1 -1
q)(~':) 1 1 1 2 2 3 4 5 5 5 6 6    / same as the previous item?
011010001101b
q)not (~':) 1 1 1 2 2 3 4 5 5 5 6 6
100101110010b
q)differ 1 1 1 2 2 3 4 5 5 5 6 6   / 1b = a new run starts
100101110010b
q)L:1 1 1 2 2 3 4 5 5 5 6 6
q)where differ L
0 3 5 6 7 10
q)(where differ L) cut L
1 1 1
2 2
,3
,4
5 5 5
6 6
q)runs:(where differ L) cut L
q)ct:count each runs
q)runs where ct=max ct             / the longest runs
1 1 1
5 5 5
q)runs where ct=max ct:count each runs:(where differ L) cut L
1 1 1
5 5 5
q)L:9 8 7 11 10 12 13
q)(where -0W>':L) cut L            / cut where it goes up → falling runs
9 8 7
11 10
,12
,13
q)(where 0W<':L) cut L             / cut where it goes down → rising runs
,9
,8
7 11
10 12 13
```

- For the unary form, the first item's "previous" is the function's identity: 0 for `-` and 1 for `%`.
- `-0W` and `0W` as the starting value make the first item always start a run. This is why q has integer infinities.

### 6.8 General Application

Brackets and juxtaposition are sugar for `@` (one argument) and `.` (a list of arguments).

```q
q)L:(1 2;3 4 5; enlist 6)
q)L[0]
1 2
q)L 1
3 4 5
q)L[0 2]
1 2
,6
q)L[1][2]
5
q)L[1; 2]
5
q)d:`a`b`c!(1 2; 3 4 5; enlist 6)
q)d[`a]
1 2
q)d `a
1 2
q)d[`a`c]
1 2
,6
q)d[`a][1]
2
q)d[`a; 1]
2
q)f:{x*x}
q)f[0]
0
q)f 1
1
q)f[0 2]
0 4
q)g:{x+y}
q)g[1][2]
3
q)g[1;2]
3
```

### 6.8.1 Apply At `@` (unary)

```q
q)10 20 30 40@1
20
q)L:10 20 30 40
q)L@1
20
q)@[L; 1]
20
q)count@L
4
q)@[count; L]
4
q){x*x}@L
100 400 900 1600
q)d:`a`b`c!10 20 30
q)d@`a
10
q)@[d;`b]
20
q)f:{6*7}
q)f[]
42
q)@[f; ::]                         / nullary: pass ::
42
q)f@(::)
42
q)f@43                             / any argument works; it's ignored
42
q)t:([]c1:1 2 3; c2:`a`b`c)
q)t@1                              / table = list of rows
c1| 2
c2| `b
q)d@`b
20
q)kt:([k:`a`b`c] v:1.1 2.2 3.3)
q)kt@`c                            / keyed table = dictionary
v| 3.3
```

- **Atomic** functions, lists and dictionaries give an output with the same shape as the input.
- An **aggregate** function collapses the top level.
- A **uniform** function gives an output of the same length as the input.

### 6.8.2 Apply `.` (list of arguments)

```q
q)L:(10 20 30; 40 50)
q)L[1][0]
40
q)L[1; 0]
40
q)L . 1 0                          / put spaces around .
40
q)d:`a`b`c!(10 20 30; 40 50; enlist 60)
q)d[`b][0]
40
q)d[`b; 0]
40
q)d . (`b; 0)
40
q)g:{x+y}
q)g[1; 2]
3
q)g . 1 2                          / like Python f(*args)
3
q)f:g
q)f . 1 2                          / works for any valence: dynamic dispatch
3
q)h:{x+y+z}
q)f:h
q)f . 1 2 3
6
q)f:{x*x}
q)f@5
25
q)f . enlist 5                     / unary: enlist the argument
25
q)f . enlist 1 2 3                 / ONE argument, which is the list 1 2 3
1 4 9
q)m:(1 2 3;4 5 6)
q)m[0;]
1 2 3
q)m . (0; ::)                      / elided index = ::
1 2 3
q)m . (::; 1)
2 5
q)f:{6*7}
q)f . enlist (::)                  / nullary
42
q)f . enlist 42
42
```

- The right argument of `.` **must be a list**. `.` can do everything `@` can.

## 7. Transforming Data

### 7.1.1 Basic Data Types

A type can be written three ways: as a **symbol**, a **char** or a **short** number.

| type | symbol | char | num |
|---|---|---|---|
| boolean | `` `boolean `` | B | 1h |
| guid | `` `guid `` | G | 2h |
| byte | `` `byte `` | X | 4h |
| short | `` `short `` | H | 5h |
| int | `` `int `` | I | 6h |
| long | `` `long `` | J | 7h |
| real | `` `real `` | E | 8h |
| float | `` `float `` | F | 9h |
| char | `` `char `` | C | 10h |
| symbol | `` ` `` | S | 11h |
| timestamp | `` `timestamp `` | P | 12h |
| month | `` `month `` | M | 13h |
| date | `` `date `` | D | 14h |
| datetime | `` `datetime `` | Z | 15h |
| timespan | `` `timespan `` | N | 16h |
| minute | `` `minute `` | U | 17h |
| second | `` `second `` | V | 18h |
| time | `` `time `` | T | 19h |

### 7.1.2 The `type` Operator

```q
q)type 42                    / atom → negative
-7h
q)type 10 20 30              / simple list → positive
7h
q)type 98.6
-9h
q)type 1.1 2.2 3.3
9h
q)type `a
-11h
q)type `a`b`c
11h
q)type "z"
-10h
q)type "abc"
10h
q)type 0W                    / infinities and nulls have their own type
-7h
q)type 0N
-7h
q)type -0w
-9h
q)type 0n
-9h
q)type `
-11h
q)type (42h; 42i; 42j)       / general list
0h
q)type (1 2 3; 10 20 30)
0h
q)type ()
0h
q)type (`a`b`c!10 20 30)     / dictionary
99h
q)type ([k:`a`b`c] v:10 20 30)   / keyed table = dictionary
99h
q)type ([] c1:`a`b`c; c2:10 20 30)   / table
98h
```

| type | meaning |
|---|---|
| negative | atom |
| positive | simple list |
| `0h` | general list |
| `98h` | table |
| `99h` | dictionary or keyed table |

### 7.1.3 Type of a Variable

A variable has the type of **whatever value it holds right now**. Nothing is declared.

```q
q)a:42
q)type a
-7h
q)a:"abc"
q)type a
10h
```

Globals are stored in an ordinary **dictionary** named `` `. `` (name → value):

```q
q)value `.                   / fresh session: empty
q)a:42
q)value `.
a| 42
q)f:{x*x}
q)value `.
a| 42
f| {x*x}
```

- Assigning a global **upserts** its name into this dictionary. That's why `` `a set 43 `` and `` get `a `` work.

### 7.2 Cast `$`

`` target$value ``. The target can be a short (`7h`), a lowercase char (`"j"`) or a symbol (`` `long ``). Cast happens at runtime.

### 7.2.1 Casts that Widen (no information lost)

```q
q)7h$42i                     / int → long
42
q)6h$42                      / long → int
42i
q)9h$42                      / long → float
42f
q)"j"$42i                    / char form
42
q)"i"$42
42i
q)"f"$42
42f
q)`int$42                    / symbol form: the most readable
42i
q)`long$42i
42
q)`float$42
42f
```

### 7.2.2 Casts across Disparate Types

These work because the underlying value is just a number.

```q
q)`char$42                   / ASCII code
"*"
q)`long$"\n"
10
q)`date$0                    / days since 2000.01.01
2000.01.01
q)`int$2001.01.01            / 2000 was a leap year
366i
q)`long$12:00:00.0000000000  / timespan = nanoseconds since midnight
43200000000000
q)`timespan$0
0D00:00:00.000000000
```

### 7.2.3 Casts that Narrow (information lost)

```q
q)`long$12.345
12
q)`short$123456789           / too big → capped at the max short
32767h
q)`boolean$0                 / C style: 0 → 0b, anything else → 1b
0b
q)`boolean$0.0
0b
q)`boolean$123
1b
q)`boolean$-12.345
1b
q)`date$2015.01.02D10:20:30.123456789    / extract the parts of temporal values
2015.01.02
q)`year$2015.01.02
2015i
q)`month$2015.01.02
2015.01m
q)`mm$2015.01.02
1i
q)`dd$2015.01.02
2i
q)`hh$10:20:30.123456789
10i
q)`minute$10:20:30.123456789
10:20
q)`uu$10:20:30.123456789
20i
q)`second$10:20:30.123456789
10:20:30
q)`ss$10:20:30.123456789
30i
```

- Prefer `` `mm$d `` over dot notation `d.mm`, because dot notation doesn't work inside functions.

### 7.2.4 Casting Integral Infinities

Widening an infinity gives a **finite** number: the same bit pattern, read as the wider type.

```q
q)`int$0Wh
32767i
q)`int$-0Wh
-32767i
q)`long$0Wi
2147483647
q)`long$-0Wi
-2147483647
```

### 7.2.5 Coercing Types

```q
q)L:10 20 30 40
q)L[1]:42h                   / short into a long list
'type
q)L,:43h
'type
q)L[1]:(type L)$42h          / cast to the list's own type (positive type → works with $)
q)L,:(type L)$43h
q)L
10 42 30 40 43
```

### 7.2.6 Cast is Atomic

```q
q)"i"$10 20 30               / atomic on the right
10 20 30i
q)`float$(42j; 42i; 42j)
42 42 42f
q)`short`int`long$42         / atomic on the left
42h
42i
42
q)"ijf"$98.6                 / rounds to an integer
99i
99
98.6
q)"ijf"$10 20 30             / both sides, pairwise
10i
20
30f
```

### 7.3.1 Data to Strings: `string`

```q
q)string 42
"42"
q)string 4                   / always a LIST of char
,"4"
q)string 42i                 / no type suffix
"42"
q)a:2.0
q)string a
,"2"
q)f:{x*x}
q)string f
"{x*x}"
q)string 1 2 3               / pseudo-atomic: applies to each atom
,"1"
,"2"
,"3"
q)string "string"            / on a string: each char becomes its own string!
,"s"
,"t"
,"r"
,"i"
,"n"
,"g"
q)string (1 2 3; 10 20 30)
,"1" ,"2" ,"3"
"10" "20" "30"
q)string `Life`the`Universe`and`Everything    / symbols → strings
"Life"
"the"
"Universe"
"and"
"Everything"
```

### 7.3.2 Creating Symbols from Strings: `` `$ ``

```q
q)`$"abc"
`abc
q)`$"Hello World"            / the only way to get spaces into a symbol
`Hello World
q)`$"Zaphod \"Z\""
`Zaphod "Z"
q)`$"Zaphod \n"              / leading and trailing whitespace is trimmed
`Zaphod
q)string `$" abc "
"abc"
q)`$("Life";"the";"Universe";"and";"Everything")   / atomic: a list of strings
`Life`the`Universe`and`Everything
```

- Use `` `$ ``, **not** `` `symbol$ ``, which gives an error. This is a common beginner mistake.

### 7.3.3 Parsing Data from Strings: `"X"$`

An **uppercase** type char parses the text. Bad text gives a **null**, not an exception.

```q
q)"J"$"42"
42
q)"F"$"42"
42f
q)"F"$"42.0"
42f
q)"I"$"42.0"                 / not a valid int → null
0Ni
q)"I"$" "
0Ni
q)"D"$"12.31.2014"           / date parsing is flexible
2014.12.31
q)"D"$"12-31-2014"
2014.12.31
q)"D"$"12/31/2014"
2014.12.31
q)"D"$"12/1/2014"
2014.12.01
q)"D"$"2014/12/31"
2014.12.31
q)value "{x*x}"              / string → function (value = the q interpreter)
{x*x}
q)parse "{x*x}"              / parse only (no evaluation)
{x*x}
```

- Lowercase `"j"$` **casts**. Uppercase `"J"$` **parses** a string.
- Whether `"D"$` reads `12/1/2014` as month/day or day/month depends on the `\z` setting. The default is month/day.

### 7.4 Creating Typed Empty Lists

```q
q)type ()
0h
q)L:()
q)type L
0h
q)L,:42                      / the first atom appended sets the type
q)type L
7h
q)c1:()
q)c1,:42                     / meant to be floats, but now it's a long list...
q)c1,:98.6
'type
q)c1:`float$()               / fix: start with a typed empty list
q)c1,:42
'type
q)c1,:98.6
q)c1
,98.6
q)0#10 20 30                 / 0# keeps the type
`long$()
q)0#0                        / idiom for typed empty lists
`long$()
q)0#0.0
`float$()
q)0#`
`symbol$()
```

- There's no way to type a **nested** empty list.

### 7.5 Enumerations

**The big idea:** store a long, repetitive list of symbols as a **short list of unique names** plus **integer positions** into it. You still **see names**, but q works with **integers**: they're fast to search, small to store and quick to read from disk.

### 7.5.1 Traditional Enumerations

It's the same idea as a Java `enum`: you write names, but the computer stores numbers.

```java
enum Color { RED, GREEN, BLUE }   // stored as 0, 1, 2
```

Enumerations have three classic benefits:

1. **Readable names** instead of magic numbers.
2. **Type checking:** only values from the list are allowed.
3. **Namespacing:** `Color.BLUE` and `Note.BLUE` are different things.

q adds a fourth, and it's the main reason q uses them: **data normalization**, for speed and size.

### 7.5.2 Data Normalization (by hand, no `$` yet)

**The problem:** a million trades, but only a few stock names repeated over and over. Text is slow to compare and wastes space, and the same name is stored hundreds of thousands of times.

**The trick:** store each name **once** (`u`), then store each item's **position** in `u` (`k`).

```q
q)v:`ibm`aapl`ibm`ibm`msft`aapl`ibm    / imagine 1,000,000 items
q)u:distinct v                         / unique names (or known in advance)
q)u
`ibm`aapl`msft
q)k:u?v                                / position of each v item in u
q)k
0 1 0 0 2 1 0
q)u[k]                                 / u and k rebuild v: nothing is lost
`ibm`aapl`ibm`ibm`msft`aapl`ibm
q)v~u[k]
1b
```

```
u:   0=ibm   1=aapl   2=msft

v:   ibm  aapl  ibm  ibm  msft  aapl  ibm
k:    0    1     0    0    2     1     0
```

| | `v` (the original) | `u` + `k` (normalized) |
|---|---|---|
| Storage | the text, repeated x times: `b*x` | the text once, plus small ints: `a*b + 4*x` |
| Search | compare text (slow) | compare integers (fast) |
| Disk | variable-length items | one fixed-size block of ints |
| Rename a stock | change every occurrence | change one item in `u` |

(a = count of u, b = name length, x = count of v)

```q
q)v:`ccccccc`bbbbbbb`aaaaaaa`ccccccc`ccccccc`bbbbbbb
q)u:distinct v
q)u
`ccccccc`bbbbbbb`aaaaaaa
q)k:u?v
q)k
0 1 2 0 0 1
```

- It's like a **lookup table** in SQL: `k` is the `stock_id` column, and `u` is the `stocks` table.
- `v = u·k` (the "Advanced" box): v is "apply k, then apply u", which is exactly `u[k]`.

### 7.5.3 Enumerating Symbols: `` `u$v ``

`$` with a domain **name** on the left does 7.5.2 for you. It stores `k` underneath but **displays names**.

```q
q)u:`aapl`ibm`msft
q)v:`ibm`aapl`ibm`ibm`msft`aapl`ibm
q)ev:`u$v                    / "enumerate v over the domain u"
q)ev
`u$`ibm`aapl`ibm`ibm`msft`aapl`ibm
q)`int$ev                    / the hidden positions (= k)
1 0 1 1 2 0 1i
q)`u$`ibm`goog               / every value must already be in u
'cast
```

```
what you see:    `u$`ibm`aapl`ibm ...
what's stored:   1 0 1 ...  + a link to u
```

- `` `u `` has a backtick because `$` needs the **name** of the domain variable (call-by-name).
- **Convention:** in kdb+, all symbol columns of all tables are enumerated over **one** domain called **`sym`**. On disk this is the "sym file".
- Enumeration indices are 32-bit.

### 7.5.4 Using Enumerated Symbols

An enumerated list behaves **just like** the original:

```q
q)sym:`g`aapl`msft`ibm
q)v:`aapl`ibm`aapl`g`msft`aapl
q)ev:`sym$v
q)v[3]
`g
q)ev[3]
`sym$`g
q)v[3]:`ibm
q)ev[3]:`ibm                 / assign a plain symbol; q converts it
q)v=`ibm
010100b
q)ev=`ibm
010100b
q)where v=`aapl
0 2 5
q)where ev=`aapl
0 2 5
q)v?`aapl
0
q)ev?`aapl
0
q)v in `ibm`aapl
110101b
q)ev in `ibm`aapl
110101b
q)all v=ev                   / equal item by item...
1b
q)v~ev                       / ...but not identical: ~ also checks the type
0b
q)type v
11h
q)type ev
20h
```

- `=` compares **values**. `~` compares values **and type**. It's like Java's `Integer 5` vs `Long 5`: `==` on the values is true, but `equals` is false.
- That's why `select from trades where sym=`aapl` works whether or not the column is enumerated.

### 7.5.5 Type of Enumerations

Enumerations get **their own type numbers, from 20h**. Atoms are still negative and lists positive.

```q
q)sym1:`g`aapl`msft`ibm
q)type `sym1$1000000?sym1
21h                          / kdb+ 3.2; newer versions show 20h
q)sym2:`a`b`c
q)type `sym2$`c
-22h                         / atom → negative
q)sym:`b`c`a
q)type `sym$100?sym          / sym is always 20h
20h
q)sym1:`c`b`a
q)sym2:`c`b`a                / same names, same order...
q)ev1:`sym1$`a`b`a`c`a
q)ev2:`sym2$`a`b`a`c`a
q)ev1=ev2                    / equal values
11111b
q)ev1~ev2                    / ...but different domains → not identical
0b
```

- Different domains are **separate types**, because `sym1` could change later without `sym2`. It's like Java: `Color.RED` and `Light.RED` are different enum types (namespacing).

### 7.5.6 Updating an Enumerated List

Change **one** item in the domain, and **every** occurrence changes, because `ev` stores positions, not names.

```q
q)sym:`g`aapl`msft`ibm
q)ev:`sym$`g`g`msft`ibm`aapl`aapl`msft`ibm`msft`g`ibm`g
q)sym[0]:`twit               / g renamed → one assignment
q)sym
`twit`aapl`msft`ibm
q)ev                         / every g is now twit; ev itself wasn't touched
`sym$`twit`twit`msft`ibm`aapl`aapl`msft`ibm`msft`twit`ibm`twit
q)v:`g`g`msft`ibm`aapl`aapl`msft`ibm`msft`g`ibm`g
q)@[v; where v=`g; :; `twit] / a plain list: find and replace every occurrence
`twit`twit`msft`ibm`aapl`aapl`msft`ibm`msft`twit`ibm`twit
```

```
sym:        0=twit 1=aapl 2=msft 3=ibm     ← changed ONE item
ev stores:  0 0 2 3 1 1 2 3 2 0 3 0        ← unchanged
ev shows:   twit twit msft ibm ...         ← new name everywhere
```

- `@[v; idx; :; x]` is **amend**: assign `x` at the positions `idx`. It's covered later in the book.
- It's like SQL's `UPDATE stocks SET name='twit' WHERE id=0`.
- **Warning:** never edit or reorder the sym list by hand. All tables share it, so every item would point to the **wrong name**, and the database would be corrupted. **Only append** to it.

### 7.5.7 Dynamically Appending to an Enumeration Domain: `` `sym? ``

A new name that isn't in the domain can't be enumerated with `$`:

```q
q)sym:`g`aapl`msft`ibm
q)v:1000000?sym
q)ev:`sym$v
q)v,:`twtr                   / a plain list: fine
q)ev,:`twtr                  / not in sym → no position
'cast
q)sym,:`twtr                 / fix 1: append to the domain first
q)ev,:`twtr
```

Fix 2 is `?`, which uses the same syntax as `$` but **appends missing names to the domain automatically**:

```q
q)sym:()                     / build a domain from nothing
q)`sym$`g
'cast
q)`sym?`g
`sym$`g
q)sym
,`g
q)`sym?`ibm`aapl
`sym$`ibm`aapl
q)sym
`g`ibm`aapl
q)`sym?`g`msft               / g is reused (not duplicated); msft is appended
`sym$`g`msft
q)sym
`g`ibm`aapl`msft
q)ev,:`sym?`twtr             / the original problem, solved
```

| | `` `sym$x `` | `` `sym?x `` |
|---|---|---|
| Name already in sym | enumerates | enumerates |
| Name not in sym | `'cast` | **appends** to sym, then enumerates |

- New names go to the **end**, so existing positions never change. This is the safe way to grow sym.
- It's like Python's "get or create": `if name not in sym: sym.append(name); return sym.index(name)`.
- Use `?` when you don't know all the names in advance, which is the usual case with live data.

### 7.5.8 Resolving an Enumeration: `value`

```q
q)sym:`g`aapl`msft`ibm
q)v:1000000?sym
q)ev:`sym$v
q)value ev                   / back to plain symbols
`aapl`g`msft`msft`ibm ..
q)v~value ev
1b
```

- You need this when moving data between databases that have different sym domains.

## 8. Tables

A table is a **flipped column dictionary**. It's stored **by column** (unlike SQL, which stores by row), and the rows are **ordered**. That makes it great for time series.

### 8.1.1 Table as Column Dictionary

```q
q)dc:`name`iq!(`Dent`Beeblebrox`Prefect;98 42 126)
q)dc[`iq;]                   / key `iq, all positions → the whole column
98 42 126
q)dc[;2]                     / all keys, position 2 → item 2 of EACH key = one record
name| `Prefect
iq  | 126
q)dc[`iq; 2]                 / key and position → one value
126
q)t:flip `name`iq!(`Dent`Beeblebrox`Prefect;98 42 126)
q)t[;`iq]                    / column
98 42 126
q)t[2;]                      / row = a record dictionary
name| `Prefect
iq  | 126
q)t[2;`iq]                   / field
126
q)type t
98h
q)t[`iq]                     / for tables, the leading ; can be dropped
98 42 126
q)t[`name`iq]
Dent Beeblebrox Prefect
98   42         126
q)t.name                     / dot notation works, but not inside functions → avoid it
`Dent`Beeblebrox`Prefect
```

- `flip` doesn't move any data. It only swaps the order of the indices: **row first, then column**.
- An empty slot means "all". `dc[;2]` (all keys, item 2) gives the same record as `t[2]`:

```
       index:   0      1           2
name |        Dent   Beeblebrox  Prefect
iq   |        98     42          126
```

| Expression | Slot 1 | Slot 2 | Result |
|---|---|---|---|
| `` dc[`iq;] `` | `` `iq `` | all | the column `98 42 126` |
| `dc[;2]` | all keys | `2` | record `` name\|`Prefect; iq\|126 `` |
| `` dc[`iq;2] `` | `` `iq `` | `2` | `126` |
| `t[2]` / `t[2;]` | row `2` | all | the same record as `dc[;2]` |

### 8.1.2 Table Display

```q
q)dc
name| Dent Beeblebrox Prefect
iq  | 98   42         126
q)t                          / the transpose of the dictionary display
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
```

### 8.1.3 Table-Definition Syntax `([] c1:L1; ...)`

```q
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)t~flip `name`iq!(`Dent`Beeblebrox`Prefect;98 42 126)
1b
q)c1:`Dent`Beeblebrox`Prefect
q)c2:98 42 126
q)([] c1; c2)                / the variable names become the column names
c1         c2
--------------
Dent       98
Beeblebrox 42
Prefect    126
q)([] c1:1+til 5; c2:5#42)   / any expression works
c1 c2
-----
1  42
2  42
3  42
4  42
5  42
q)([] c1:`a`b`c; c2:42; c3:98.6)   / atoms are extended (this is NOT a default value)
c1 c2 c3
----------
a  42 98.6
b  42 98.6
c  42 98.6
q)([] c1:`a; c2:100)         / all atoms → error
'rank
q)([] enlist `a; c2:100)     / enlist one of them; the unnamed column gets the name x
x c2
-----
a 100
q)`c1`c2`c3!(`a`b`c;42;1.1)
c1| `a`b`c
c2| 42
c3| 1.1
q)flip `c1`c2`c3!(`a`b`c;42;1.1)   / flip extends atoms too
c1 c2 c3
---------
a  42 1.1
b  42 1.1
c  42 1.1
```

- The `:` here is a **separator, not assignment**.
- **Don't omit the `[]`**. Without it you get a plain list, and the `:` really does assign.

### 8.1.4 Table Metadata

```q
q)cols t
`name`iq
q)meta t                     / c = column, t = type char, f = foreign key, a = attribute
c   | t f a
----| -----
name| s
iq  | j
q)meta ([] c1:1 2 3; c2:(1 2; enlist 3; 4 5 6))   / uppercase J = every field is a list of longs
c | t f a
--| -----
c1| j
c2| J
q)t2:([] c1:1 2 3; c2:(1 2; enlist 3; 4 5 6))
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)tables `.                  / table names in the root namespace (same as \a)
`t`t2
```

### 8.1.5 Records

```q
q)count t                    / number of rows
3
q)t[0]
name| `Dent
iq  | 98
q)t[1]
name| `Beeblebrox
iq  | 42
q)value t[1]                 / the row values only, without column names
`Beeblebrox
42
```

### 8.1.6 Flipped Column Dictionary vs. List of Records

A list of **conforming** dictionaries (same keys) is **automatically** turned into a table:

```q
q)type (`name`iq!(`Dent;98); `nome`iq!(`Beeblebrox;42))   / different keys → general list
0h
q)type (`name`iq!(`Dent;98); `name`iq!(`Beeblebrox;42))   / same keys → table!
98h
q)enlist `a`b!10 20          / a one-row table
a  b
-----
10 20
```

- Storing by column is **fast** for column operations, but **deleting a row is expensive** (every column has to shift). Use a "deleted" flag column instead.

### 8.2 Empty Tables and Schema

```q
q)([] name:(); iq:())        / untyped: the first append decides the types (risky)
q)([] name:`symbol$(); iq:`int$())   / typed: best practice
name iq
-------
q)([] name:0#`; iq:0#0)      / shorter idiom
name iq
-------
q)([] name:0#`; iq:0#0) ~ ([] name:`symbol$(); iq:`long$())
1b
```

### 8.3 Basic `select` and `update`

```q
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)select from t              / all columns (no * needed)
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
q)select name from t
name
----------
Dent
Beeblebrox
Prefect
q)select c1:name, c2:iq from t     / rename columns
c1         c2
--------------
Dent       98
Beeblebrox 42
Prefect    126
q)update iq:iq%100 from t    / replace a column (returns a copy)
name       iq
---------------
Dent       0.98
Beeblebrox 0.42
Prefect    1.26
```

- The result of `select` is always a table. `select` and `from` aren't functions; they're template syntax.

### 8.4.1 and 8.4.2 Keyed Tables

A **keyed table** is a **dictionary** that maps a **table of keys** to a **table of values**. It's a dictionary, so its type is `99h`, not 98h. Key uniqueness is **not enforced**.

```q
q)v:flip `name`iq!(`Dent`Beeblebrox`Prefect;98 42 126)
q)k:flip (enlist `eid)!enlist 1001 1002 1003
q)kt:k!v
q)kt
eid | name       iq
----| --------------
1001| Dent       98
1002| Beeblebrox 42
1003| Prefect    126
```

### 8.4.3 Keyed-Table Definition Syntax

```q
q)kt:(flip (enlist `eid)!enlist 1001 1002 1003)!flip `name`iq!(`Dent`Beeblebrox`Prefect;98 42 126)
q)kt:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)   / key columns go inside []
q)ktempty:([eid:()] name:(); iq:())
q)ktempty:([eid:`int$()] name:`symbol$(); iq:`int$())   / the book has `symbol$name:() (a typo)
q)ktempty:([eid:0#0] name:0#`; iq:0#0)
```

### 8.4.4 Accessing Records of a Keyed Table

```q
q)kt[(enlist `eid)!enlist 1002]    / full key record (clumsy)
name| `Beeblebrox
iq  | 42
q)kt[1002]                   / just the key value
name| `Beeblebrox
iq  | 42
q)kt[1002][`iq]
42
q)kt[1002;`iq]
42
```

- Adding a key changes row access from **row number** to **key value**.

### 8.4.5 Retrieving Multiple Records

```q
q)kt[1001]
name| `Dent
iq  | 98
q)kt 1001
name| `Dent
iq  | 98
q)kt[1001 1002]              / a simple list of keys does NOT work for a single-column key
'length
q)kt[(enlist 1001;enlist 1002)]
name       iq
-------------
Dent       98
Beeblebrox 42
q)kt[flip enlist 1001 1002]
name       iq
-------------
Dent       98
Beeblebrox 42
q)kt ([] eid:1001 1002)      / slick: look up with a table of keys
name       iq
-------------
Dent       98
Beeblebrox 42
q)([] eid:1001 1002)#kt      / take: a sub keyed table
eid | name       iq
----| -------------
1001| Dent       98
1002| Beeblebrox 42
```

### 8.4.6 Reverse Lookup

```q
q)kts:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect)
q)kts
eid | name
----| ----------
1001| Dent
1002| Beeblebrox
1003| Prefect
q)kts?([] name:`Prefect`Dent)    / value → key
eid
----
1003
1001
```

### 8.4.7 Components of a Keyed Table

```q
q)key kt                     / table of keys
eid
----
1001
1002
1003
q)value kt                   / table of values
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
q)keys kt                    / key column names
,`eid
q)cols kt                    / all columns
`eid`name`iq
```

### 8.4.8 Tables vs. Keyed Tables: `xkey` and `n!`

```q
q)t:([] eid:1001 1002 1003; name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)`eid xkey t                / table → keyed table
eid | name       iq
----| --------------
1001| Dent       98
1002| Beeblebrox 42
1003| Prefect    126
q)kt:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)() xkey kt                 / keyed table → table
eid  name       iq
-------------------
1001 Dent       98
1002 Beeblebrox 42
1003 Prefect    126
q)1!t                        / key the first 1 column
eid | name       iq
----| --------------
1001| Dent       98
1002| Beeblebrox 42
1003| Prefect    126
q)0!kt                       / 0 keys = unkey
eid  name       iq
-------------------
1001 Dent       98
1002 Beeblebrox 42
1003 Prefect    126
q)`eid xkey `t               / call-by-name: changes t itself
`t
q)t
eid | name       iq
----| --------------
1001| Dent       98
1002| Beeblebrox 42
1003| Prefect    126
q)() xkey `kt
`kt
q)kt
eid  name       iq
-------------------
1001 Dent       98
1002 Beeblebrox 42
1003 Prefect    126
q)t:([] eid:1001 1002 1003 1001; name:`Dent`Beeblebrox`Prefect`Dup)
q)ktdup:`eid xkey t          / duplicate keys: no error
q)ktdup
eid | name
----| ----------
1001| Dent
1002| Beeblebrox
1003| Prefect
1001| Dup
q)ktdup 1001                 / lookup only finds the first one
name| Dent
q)select from ktdup where eid=1001   / select finds both
eid | name
----| ----
1001| Dent
1001| Dup
```

- `xkey` and `!` work on **copies**. Pass the name (`` `t ``) to change the original.

### 8.4.9 and 8.4.10 Compound Primary Key

```q
q)ktc:([lname:`Dent`Beeblebrox`Prefect; fname:`Arthur`Zaphod`Ford]; iq:98 42 126)
q)ktc
lname      fname | iq
-----------------| ---
Dent       Arthur| 98
Beeblebrox Zaphod| 42
Prefect    Ford  | 126
q)ktc[`lname`fname!`Beeblebrox`Zaphod]
iq| 42
q)ktc[`Dent`Arthur]          / just the key values
iq| 98
q)ktc:([lname:`symbol$();fname:`symbol$()] iq:`int$())   / empty, typed
q)ktc:([lname:0#`;fname:0#`] iq:0#0)
q)ktc:(flip `lname`fname!(`Dent`Beeblebrox`Prefect;`Arthur`Zaphod`Ford))!flip (enlist `iq)!enlist 98 42 126
q)ktc (`Dent`Arthur;`Prefect`Ford)     / a list of compound keys works
iq
---
98
126
q)ktc ([] lname:`Dent`Prefect; fname:`Arthur`Ford)
iq
---
98
126
q)K:([] lname:`Dent`Prefect; fname:`Arthur`Ford)
q)K#ktc
lname   fname | iq
--------------| ---
Dent    Arthur| 98
Prefect Ford  | 126
```

### 8.4.11 Extracting Column Data

```q
q)kts:([k:101 102 103] v1:`a`b`c; v2:1.1 2.2 3.3)
q)kts
k  | v1 v2
---| ------
101| a  1.1
102| b  2.2
103| c  3.3
q)ktc:([k1:`a`b`c;k2:`x`y`z] v1:`a`b`c; v2:1.1 2.2 3.3)
q)ktc
k1 k2| v1 v2
-----| ------
a  x | a  1.1
b  y | b  2.2
c  z | c  3.3
q)kts[([] k:101 103)]
v1 v2
------
a  1.1
c  3.3
q)ktc[([] k1:`a`c;k2:`x`z)]
v1 v2
------
a  1.1
c  3.3
q)kts[([] k:101 103)][`v1]
`a`c
q)ktc[([] k1:`a`c;k2:`x`z)][`v1`v2]
a   c
1.1 3.3
q)kts[([] k:101 103); `v1]   / indexing at depth
`a`c
q)ktc[([] k1:`a`c;k2:`x`z); `v1`v2]
a   c
1.1 3.3
```

### 8.5 Foreign Keys and Virtual Columns

A **foreign key** is a column **enumerated over a keyed table** (`` `kt$ ``). It's the same idea as `` `sym$ ``, with the same referential integrity: values not in the key give `'cast`.

```q
q)kt:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)`kt$1002 1001 1001 1003 1002 1003
`kt$1002 1001 1001 1003 1002 1003
q)`long$`kt$1002 1001 1001 1003 1002 1003   / the hidden row indices
1 0 0 2 1 2
q)1003=`kt$1002 1001 1003 1002 1003
00101b
q)`kt$1004                   / not a key in kt
'cast
q)tdetails:([] eid:`kt$1003 1001 1002 1001 1002 1001; sc:126 36 92 39 98 42)
q)meta tdetails              / f column = the target table
c  | t f  a
---| ------
eid| j kt
sc | j
q)fkeys tdetails
eid| kt
q)meta update value eid from tdetails    / 8.5.3: value resolves it → plain longs
c  | t f a
---| -----
eid| j
sc | j
q)select eid.name, sc from tdetails      / 8.5.4: fk.column = an implicit left join
name       sc
--------------
Prefect    126
Dent       36
Beeblebrox 92
Dent       39
Beeblebrox 98
Dent       42
```

- The book's `1003=` example shows `000101b`, but that doesn't match its own 5-item list. I've written `00101b`, which is what the list gives (1003 is at position 2). Check this in q.
- Joins can be chained: `select name.street.city.zip.country from residents`.

### 8.6 Working with Tables and Keyed Tables

```q
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)kt:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
```

### 8.6.1 Appending Records

```q
q)t,:`name`iq!(`W; 26)       / a record: any field order
q)t,:`iq`name!(200; `Albert)
q)t
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
W          26
Albert     200
q)t,:(`H; 142)               / plain row values: must be in column order
q)t,:(97;`J)
'type
q)t
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
W          26
Albert     200
H          142
```

### 8.6.2 First and Last Records (with t back to its 3 rows)

```q
q)first t
name| `Dent
iq  | 98
q)last t
name| `Prefect
iq  | 126
q)first kt                   / on a keyed table: the value table
name| `Dent
iq  | 98
q)last kt
name| `Prefect
iq  | 126
q)2#t
name       iq
-------------
Dent       98
Beeblebrox 42
q)-3#kt
eid | name       iq
----| --------------
1001| Dent       98
1002| Beeblebrox 42
1003| Prefect    126
```

- Tables are ordered, so `first` and `last` work as aggregates with no `ORDER BY` needed.

### 8.6.3 Find `?`

```q
q)t?`name`iq!(`Dent;98)      / row number
0
q)t?(`Dent;98)
0
q)t?((`Dent;98);(`Prefect;126))
0 2
q)kt?`name`iq!(`Dent;98)     / keyed table → reverse lookup gives the key
eid| 1001
q)kt?(`Dent;98)
eid| 1001
q)t1:([] eid:1001 1002 1003)
q)t1?enlist each 1001 1002   / a single column needs enlisted values
0 1
q)t1?([] eid:1001 1002)
0 1
```

### 8.6.4 Union with `,`

```q
q)t,`name`iq!(`Slaartibartfast; `123)    / , on a copy: NO type check
name            iq
--------------------
Dent            98
Beeblebrox      42
Prefect         126
Slaartibartfast `123
q)t,(`Slaartibartfast; 110)  / a plain row with , → a general list, not a table
`name`iq!(`Dent;98)
`name`iq!(`Beeblebrox;42)
`name`iq!(`Prefect;126)
`Slaartibartfast
110
q)t,([] name:1#`W; iq:1#26)  / table , table (same meta) = UNION ALL
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
W          26
q)t,t
name       iq
--------------
Dent       98
Beeblebrox 42
Prefect    126
Dent       98
Beeblebrox 42
Prefect    126
q)t,([] iq:1#42; name:`W)    / different column order (newer kdb+ allows it)
'mismatch
q)kt,([eid:1003 1004] name:`Prefect`W; iq:150 26)   / keyed tables: UPSERT
eid | name       iq
----| --------------
1001| Dent       98
1002| Beeblebrox 42
1003| Prefect    150
1004| W          26
```

### 8.6.5 Coalesce `^`

Like `,` (upsert), except that **nulls on the right don't overwrite** the left.

```q
q)([k:`a`b`c] v:10 0N 30)^([k:`a`b`c] v:100 200 0N)
k| v
-| ---
a| 100
b| 200
c| 30
q)([k:`a`b`c`x] v:10 0N 30 40)^([k:`a`b`c`y]; v:100 200 0N 0N)
k| v
-| ---
a| 100
b| 200
c| 30
x| 40
y|
```

- `^` is slower than `,` because it has to check for nulls.

**How coalesce works:** `x^y` gives `y`, except where `y` is **null**; there it uses `x`. The right side wins unless it's null. It's like SQL's `COALESCE(y, x)`.

```q
q)0^5
5
q)0^0N
0
q)0^1 0N 3 0N                / fill nulls with a default
1 0 3 0
q)10 20 30 40^1 0N 3 0N      / item by item
1 20 3 40
q)d1:`a`b`c!10 20 30
q)d2:`b`c`d!200 0N 400
q)d1^d2                      / dictionaries: merge, but nulls don't overwrite
a| 10
b| 200
c| 30
d| 400
q)d1,d2                      / compare: , lets the null overwrite
a| 10
b| 200
c|
d| 400
```

| | `,` (upsert) | `^` (coalesce) |
|---|---|---|
| Common key, right has a value | right wins | right wins |
| Common key, right is **null** | null **overwrites** | **left kept** |
| New key on the right | added | added |

- **Use case:** `old^new` with a partial price update. The prices that arrived get updated, and the missing ones (null) keep their old value.

### 8.6.6 Column Join `,'`

```q
q)([] c1:`a`b`c),'([] c2:100 200 300)   / side by side (same row count)
c1 c2
------
a  100
b  200
c  300
q)([] c1:`a`b`c; c2:1 2 3),'([] c2:100 200 300)   / common column: the right side wins
c1 c2
------
a  100
b  200
c  300
q)([k:1 2 3] v1:10 20 30),'([k:3 4 5] v2:1000 2000 3000)   / keyed: aligned by key
k| v1 v2
-| -------
1| 10
2| 20
3| 30 1000
4|    2000
5|    3000
```

### 8.7 Complex Column Data

Prefer **flat** columns, because they're faster. A nested column is possible, but **nested columns mean lots of iterators**.

```q
q)tf:([] d:2015.01.01 2015.01.02; l:67.9 72.8; h:82.1 88.4)   / flat (normal form)
q)tf 0
d| 2015.01.01
l| 67.9
h| 82.1
q)tf `l
67.9 72.8
q)tf `h
82.1 88.4
q)tp:([] d:2015.01.01 2015.01.02; lh:(67.9 82.10; 72.8 88.4))  / nested pairs
q)tp 0
d | 2015.01.01
lh| 67.9 82.1
q)tp `lh
67.9 82.1
72.8 88.4
q)tm:([] wk:2015.01.01 2015.01.08; rv:(38.92 67.34; 16.99 5.14 128.23 31.69))
q)tm                         / compound column: every field is a list of floats
wk         rv
----------------------------------
2015.01.01 38.92 67.34
2015.01.08 16.99 5.14 128.23 31.69
q)select wk, srt:desc each rv, avgr:avg each rv, hi:max each rv from tm
wk         srt                     avgr    hi
-------------------------------------------------
2015.01.01 67.34 38.92             53.13   67.34
2015.01.08 128.23 31.69 16.99 5.14 45.5125 128.23
q)select wk, drp:neg 1_'deltas each desc each rv from tm   / drops between ranked values
wk         drp
---------------------------
2015.01.01 ,28.42
2015.01.08 96.54 14.7 11.85
```

### 8.7.3 Compound Foreign Key

```q
q)ktc:([lname: `Dent`Beeblebrox`Prefect; fname:`Arthur`Zaphod`Ford]; iq:98 42 126)
q)tdetails:([] name:`ktc$(`Beeblebrox`Zaphod;`Prefect`Ford;`Beeblebrox`Zaphod); sc:36 126 42)
q)select name.lname, name.iq, sc from tdetails
lname      iq  sc
------------------
Beeblebrox 42  36
Prefect    126 126
Beeblebrox 42  42
q)([] name:`ktc$();sc:`long$())   / empty schema with a foreign key
name sc
-------
q)ktc:([k1:1 2 3; k2:2001.01.01 2001.01.02 2001.01.03] v: 1. 2. 3.)
q)tfc:([] fk:`ktc$(); s:`symbol$())
q)tfc,:(`ktc$(1; 2001.01.01); `a)
q)tfc,:(`ktc$(1; 2015.01.01); `a)   / no such key → referential integrity
'cast
```

### 8.8 Attributes

`` `x#list `` attaches metadata so q can use faster algorithms. It's a **label that makes a promise** ("sorted", "unique", ...). Think of Python's `bisect` or Java's `Collections.binarySearch`: if you *know* a list is sorted, you can binary search it instead of scanning it.

- **Descriptive, not prescriptive.** The label describes what the list **already is**. q **checks** the promise (`'s-fail`) but never sorts or rearranges the list for you, so do it yourself first: `` `s#asc x ``.
- **`` `g# `` is the exception.** It's prescriptive: q **builds** a hash index, and it works on any list, so there's nothing to check.
- **Keep vs lose.** An operation that keeps the form keeps the label. One that breaks the form silently removes it (see `L,:0` below). `` `p# `` is fragile: **any** change removes it.
- **Syntax:** another overload of `#`. `3#x` is take, `` `a`c#dict `` takes keys, `` `s#x `` applies an attribute and `` `#x `` removes it.
- **In place:** the label goes on the existing data; no copy is made. You still assign the result, e.g. `` L:`s#L `` or `` update `s#time from `trades ``.
- **Don't apply them blindly.** They only pay off on about **1M+ items**, and they cost resources: `` `u# `` and `` `g# `` keep a hidden hash table. That's why q doesn't add them automatically (except `asc`, which adds `` `s# `` for free). Measure with `\t`:

```q
q)v:asc 10000000?1000000
q)\t do[1000; v?500000]       / with `s# (from asc): binary search
q)w:`#v                       / the same data without the label
q)\t do[1000; w?500000]       / usually much slower: a linear scan
```

| Attribute | Means | Speeds up |
|---|---|---|
| `` `s# `` | sorted ascending | binary search (`?`, `=`, `in`, `within`) |
| `` `u# `` | unique | hash lookup |
| `` `p# `` | parted (equal values are adjacent) | lookup by group, e.g. sym in a historical database |
| `` `g# `` | grouped (any list) | a hash index, like an SQL index |
| `` `# `` | remove the attribute | |

**An attribute is a check plus a speed label, not a function.** It (1) **checks** the promise (`'s-fail` / `'u-fail`) and (2) **labels** the list so later searches are fast. It never sorts or de-duplicates your data. Use the real function first, then label the result:

| You want | Function that makes it | Then label it |
|---|---|---|
| sorted | `asc x` | `` `s#asc x `` (`asc` already adds `` `s# ``) |
| unique | `distinct x` | `` `u#distinct x `` |

```q
q)`s#1 4 6 7 3               / 7 > 3 → not sorted
's-fail
q)asc 1 4 6 7 3
`s#1 3 4 6 7
q)`u#distinct 2 1 4 8 2
`u#2 1 4 8
```

### 8.8.1 Sorted `` `s# ``

```q
q)`s#1 2 4 8
`s#1 2 4 8
q)`s#2 1 3 4                 / checked
's-fail
q)asc 2 1 8 4                / asc adds `s# automatically; til doesn't
`s#1 2 4 8
q)til 5
0 1 2 3 4
q)L:`s#1 2 3 4 5
q)L,:6
q)L
`s#1 2 3 4 5 6               / still sorted → kept
q)L,:0
q)L
1 2 3 4 5 6 0                / no longer sorted → removed
q)t:([] ti:`s#00:00:00 00:00:01 00:00:03; v:98 98 100.)
q)meta t
c | t f a
--| -----
ti| v   s
v | f
q)meta `s#([] ti:00:00:00 00:00:01 00:00:03; v:98 98 100.)   / on a table → `p on the first column
c | t f a
--| -----
ti| v   p
v | f
q)d:`s#10 20 30 40 50!`a`b`c`d`e   / sorted dictionary = a step function
q)key d
`s#10 20 30 40 50
q)d 10
`a
q)d 12                       / between keys → the value of the previous key
`a
q)d 15
`a
q)d 20
`b
q)meta `s#([k:1 2 3 4] v:`d`c`b`a)
c| t f a
-| -----
k| j   s
v| s
```

### 8.8.2 Unique `` `u# ``

```q
q)`u#2 1 4 8
`u#2 1 4 8
q)`u#2 1 4 8 2
'u-fail
q)L:`u#2 1 4 8
q)L,:3
q)L
`u#2 1 4 8 3
q)L,:2                       / duplicate → attribute removed
q)L
2 1 4 8 3 2
```

- Order doesn't matter for `` `u# `` (`2 1 4 8` is fine); only duplicates do.
- Applying `` `u# `` checks and errors. Later changes never error; they just remove the label silently.
- `u#` builds a hash table (like a Python `set`/`dict`, or Java's `HashMap`), so `?` and `in` are instant. It can go on a dictionary's keys or a table column, but not on a whole dictionary or table.

### 8.8.3 Parted `` `p# ``

```q
q)`p#2 2 2 1 1 4 4 4 4 3 3   / neither sorted nor unique, but each value is in one block
`p#2 2 2 1 1 4 4 4 4 3 3
q)`p#2 2 2 1 1 4 4 4 4 3 3 2 / 2 appears in two blocks → an ugly 'u-fail
'u-fail
q)L:`p#1 1 2 3 3
q)L
`p#1 1 2 3 3
q)L,:3                       / p# is lost after almost any operation
q)L
1 1 2 3 3 3
```

- It only works on integral types (ints, dates, times, enumerated syms). Apply it **after** the list is built.
- The typical use is a historical trade database sorted by time within sym, with `` `p# `` on sym.

### 8.8.4 Grouped `` `g# ``

```q
q)`g#1 2 3 2 3 4 3 4 5 2 3 4 5 4 3 5 6
`g#1 2 3 2 3 4 3 4 5 2 3 4 5 4 3 5 6
q)L:`g#100?100
q)L
`g#12 10 1 90 73 ..
q)L,:1 1 1 1                 / g# is kept (maintained) on append
q)L
`g#12 10 1 90 73 .. 1 1 1 1
```

- It works on **any** list. It's like an SQL index, but it costs memory and slows down updates.

### 8.8.5 Remove Attribute `` `# ``

```q
q)L:`s#til 10
q)L
`s#0 1 2 3 4 5 6 7 8 9
q)`#L
0 1 2 3 4 5 6 7 8 9
```

## 9. Queries: q-sql

q-sql is q's SQL-like layer: `select`, `exec`, `update`, `delete`, plus `insert`/`upsert`, sorting and joins. **Three differences from SQL:**

1. Rows and columns are **ordered** (SQL tables are unordered sets), so "first", "last" and row number `i` make sense.
2. Tables are **stored as columns**, so every query is a vector operation on whole columns.
3. **Upsert** semantics everywhere: insert if new, update if the key exists.

The book's examples use the classic suppliers-and-parts tables (`sp.q`). Run this to follow along:

```q
s:([s:`s1`s2`s3`s4`s5] name:`smith`jones`blake`clark`adams; status:20 10 30 20 30; city:`london`paris`paris`london`athens)
p:([p:`p1`p2`p3`p4`p5`p6] name:`nut`bolt`screw`screw`cam`cog; color:`red`green`blue`red`blue`red; weight:12 17 17 14 12 19; city:`london`paris`rome`london`paris`london)
sp:([] s:`s$`s1`s1`s1`s1`s4`s1`s2`s2`s3`s4`s4`s1; p:`p$`p1`p2`p3`p4`p5`p6`p1`p2`p2`p2`p4`p5; qty:300 200 400 200 100 100 300 400 200 200 300 400)
```

- `s` = suppliers (keyed), `p` = parts (keyed), `sp` = shipments: who shipped which part, how many. `sp.s` and `sp.p` are **foreign keys** into `s` and `p` (8.5).

### 9.1 Inserting Records

`upsert` is the modern way. `insert` is kept "for nostalgia", but you'll still see it.

### 9.1.0 Append Using Assign `,:`

```q
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)t,:`name`iq!(`W; 26)          / append a record (a dictionary)
q)t,:(`Hopper; 85)              / append naked values (one row)
q)t,:(`Hopper; 85)              / again → a duplicate row (a plain table has no keys)
q)t,:(`Bob; 1.5)                / iq is long, 1.5 is a float
'type
```

- `,:` is checked for type and modifies `t` in place.
- On a **keyed** table, `,:` with an existing key **updates** that row (upsert), so the last value wins.

### 9.1.1 Basic `insert`

```q
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)`t insert (`Slartibartfast; 134)    / the table by NAME (`t), returns the new row index
,3
q)insert[`t; (`Zaphod; 42)]           / the same in prefix form
,4
```

- `insert` needs the **name** of a **global** table (call-by-name, like `` `a set 42 ``).
- It returns the indices of the new rows.
- Types must match exactly: inserting `1.5` into a long column gives `'type`.

### 9.1.2 Bulk Columnar Insert

```q
q)`t insert (`Prefect`Marvin; 126 200)   / a list of COLUMNS, not rows
5 6
```

```
(`Prefect`Marvin; 126 200)
   ↑ column name    ↑ column iq   → becomes 2 rows: (Prefect;126) (Marvin;200)
```

### 9.1.3 Insert into Empty Tables

```q
q)t:([] name:(); iq:())            / untyped empty columns
q)`t insert (`Dent; 98)
,0
q)meta t                           / the first insert decided the types
c   | t f a
----| -----
name| s
iq  | j
q)t:([] name:`symbol$(); iq:`int$())   / better: type the columns up front
q)`t insert (`Dent; 98)                / 98 is a long, but iq is int
'type
q)`t insert (`Dent; 98i)
,0
```

- **Recommendation:** always type empty columns, so a bad first insert can't set the wrong type.

### 9.1.4 Insert and Foreign Keys

```q
q)kt:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)tdetails:([] eid:`kt$1003 1001; sc:126 36)
q)`tdetails insert (1002; 42)      / 1002 exists in kt → OK
,2
q)`tdetails insert (1042; 150)     / 1042 is not a key of kt
'cast
```

- A foreign key is an enumeration (7.5), so a value that isn't in the domain gives `'cast`. That's **referential integrity for free**.

### 9.1.5 Insert into Keyed Tables

```q
q)`kt insert (1004; `Marvin; 200)      / a new key → OK
,3
q)`kt insert (1001; `Beeblebrox; 43)   / the key already exists
'insert
```

- `insert` only **adds**. It refuses an existing key. Use `upsert` to update it.

### 9.2 Upsert

### 9.2.1 Upsert Replacing Insert

```q
q)t:([] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)`t upsert (`Slartibartfast; 134)        / returns the table NAME, not indices
`t
q)`t upsert ((`Prefect; 126); (`Marvin; 200))   / bulk: a list of ROWS
`t
q)`t upsert ([] name:`Zaphod`W; iq:42 26)       / or upsert a whole table
`t
```

- **Gotcha:** bulk naked `insert` takes **columns**, but bulk naked `upsert` takes **rows**.

### 9.2.2 Upsert by Name or by Value

| You write | You pass | What happens | Like |
|---|---|---|---|
| `` `t upsert row `` | the **name** `` `t `` | `t` itself is **changed**. It returns `` `t ``. | Python `lst.append(x)` |
| `t upsert row` | the **value** `t` | `t` is **not changed**. It returns a **new table**. | Python `lst + [x]` |

```q
q)t:([] c1:`a`b; c2:10 20)
q)t upsert (`c; 30)        / BY VALUE → returns a new table...
c1 c2
-----
a  10
b  20
c  30
q)t                        / ...t is unchanged
c1 c2
-----
a  10
b  20
q)`t upsert (`c; 30)       / BY NAME → t itself changes
`t
q)t
c1 c2
-----
a  10
b  20
c  30
```

- `` `t `` is the variable's **name**, so q can find it and overwrite it. This is the same idea as `` `a set 42 `` (6.4). Plain `t` is just the **data**, so q can only return a copy. To keep it, assign it: `t:t upsert ...`.

**Why `upsert` beats `insert`:** `insert` **only** takes the name of a **global** table. `upsert` takes anything that is a table:

```q
q)t insert (`c; 30)                         / insert by value → not allowed
'type
q)([] c1:`a`b; c2:10 20) upsert (`c; 30)    / an anonymous table (no variable at all)
c1 c2
-----
a  10
b  20
c  30
q)f:{[] t:([] c1:`a`b; c2:10 20); t upsert (`c; 30)}   / a LOCAL table inside a function
q)f[]
c1 c2
-----
a  10
b  20
c  30
```

- Inside `f`, `` `t insert ... `` would fail, because a backtick name only finds **globals**, not locals (6.5).

### 9.2.3 Upsert on Keyed Tables

```q
q)kt:([eid:1001 1002 1003] name:`Dent`Beeblebrox`Prefect; iq:98 42 126)
q)`kt upsert (1001; `Beeblebrox; 43)   / the key exists → UPDATE (insert would fail)
`kt
q)`kt upsert (1004; `Marvin; 200)      / a new key → INSERT
`kt
q)kt
eid | name       iq
----| --------------
1001| Beeblebrox 43
1002| Beeblebrox 42
1003| Prefect    126
1004| Marvin     200
```

- This is the "upsert" of SQL `MERGE`, or `INSERT ... ON CONFLICT UPDATE`. It's like Python's `d[key] = value` on a dict.

### 9.2.4 Upsert on Persisted Tables

```q
q)`:/q4m3/tser set ([] c1:`a`b; c2:1.1 2.2)            / a serialized table (one file)
`:/q4m3/tser
q)`:/q4m3/tser upsert (`c; 3.3)                         / reads all, appends, rewrites the file
`:/q4m3/tser
q)get `:/q4m3/tser
c1 c2
------
a  1.1
b  2.2
c  3.3
q)`:/q4m3/tsplay/ set ([] c1:`sym?`a`b; c2:1.1 2.2)    / a splayed table (a folder, one file per column)
`:/q4m3/tsplay/
q)`:/q4m3/tsplay upsert (`sym?`c; 3.3)                  / appends to each column file, without reading it
`:/q4m3/tsplay
```

- A **serialized** table is read whole, then rewritten, so it's slow for big tables. A **splayed** table only appends to the column files, so it's fast.
- Splayed symbol columns must be **enumerated**, hence `` `sym? `` (7.5.7).
- **Gotcha:** upserting to disk **removes column attributes** (`` `s# `` etc.). Reapply them afterwards.

### 9.3 The `select` Template

### 9.3.1 Syntax

```
select <ps> <by pb> from texp <where pw>
```

| Part | Meaning | SQL equivalent |
|---|---|---|
| `ps` | select phrase: the columns to return | `SELECT ...` |
| `pb` | by phrase: the grouping | `GROUP BY ...` |
| `texp` | a table, or an expression giving a table | `FROM ...` |
| `pw` | where phrase: the filters | `WHERE ...` |

- `select` and `from` are required. The others are optional.
- **Order of evaluation:** `from` → `where` → `by` → `select`. This is the same logic as SQL.
- Subphrases are separated by **commas**. So a join `,` inside a subphrase must be in **parentheses**: `select (c1,c2) from t`.
- A nested `select` used as the table needs parentheses: `select from (select from t where c2>15) where c1=`b`.
- **Not a real function:** `select` is a template, so the names inside it (`c1`, `c2`) are **columns** (whole lists).

### 9.3.2 The Select Phrase

```q
q)t:([] c1:`a`b`c; c2:10 20 30; c3:1.1 2.2 3.3)
q)select from t                / no phrase → all columns (like SELECT *)
c1 c2 c3
---------
a  10 1.1
b  20 2.2
c  30 3.3
q)select c1, c3 from t
c1 c3
------
a  1.1
b  2.2
c  3.3
q)select c1, res:2*c2 from t   / name:expr names a computed column
c1 res
------
a  20
b  40
c  60
```

- In `res:2*c2`, the `:` is template syntax (`AS` in SQL), **not** assignment.
- Column names **can't be variables**. To build the names dynamically, use the functional form (9.12).
- A computed column can't be used by another column in the **same** select.

### 9.3.2.1 Result Column Names

```q
q)select c1, c1, 2*c2, c2+c3, c3 from t
c1 c11 c2 c21  c3
-----------------
a  a   20 11.1 1.1
b  b   40 22.2 2.2
c  c   60 33.3 3.3
```

- An unnamed column takes the name of the **leftmost column** in its expression (`2*c2` → `c2`). Duplicates get a number appended (`c11`, `c21`). If there's no column in the expression, the name is `x`.
- **Tip:** always name computed columns.

### 9.3.2.2 The Virtual Column `i`

```q
q)select ix:i, c1 from t       / i = the row number (0, 1, 2 ...), like ROW_NUMBER()
ix c1
-----
0  a
1  b
2  c
```

- `i` is not a real column. It only appears in the result if you select it.

### 9.3.2.3 `select distinct`

```q
q)select distinct from ([] c1:`a`b`a; c2:10 20 10)   / removes duplicate ROWS
c1 c2
-----
a  10
b  20
```

### 9.3.2.4 `select[]` (Limit and Sort)

```q
q)select[2] from t             / first 2 rows      (SQL: LIMIT 2)
q)select[-1] from t            / last row
q)select[1 2] from t           / 2 rows starting at row 1 (OFFSET 1 LIMIT 2)
q)select[>c2] from t           / sorted by c2 descending (< = ascending)
q)select[2; >c2] from t        / top 2 by c2 (ORDER BY c2 DESC LIMIT 2)
c1 c2 c3
---------
c  30 3.3
b  20 2.2
```

- `select[n]` is faster than `n#select ...` on a large table, because q stops early instead of building the whole result.

### 9.3.2.5 Select on Nested Columns

```q
q)tn:([] c1:`a`b`c; c2:(1 2; 3 4 5; 6 7 8 9))
q)select avg c2 from tn        / avg of the COLUMN: lengths 2,3,4 don't match
'length
q)select c1, avg each c2 from tn
c1 c2
------
a  1.5
b  4
c  7.5
```

- The same rule as 8.7.2: a name in a select is the **whole column**, so per-row operations on nested cells need `each`.

### 9.3.3 Filtering with `where`

### 9.3.3.1 Basic `where`

```q
q)select from t where c2>15
c1 c2 c3
---------
b  20 2.2
c  30 3.3
q)select from t where 101b     / any boolean list of the right length works
c1 c2 c3
---------
a  10 1.1
c  30 3.3
```

- It's the same `where` as on lists (`where 101b` → `0 2`): `c2>15` gives a boolean list, and q keeps the rows where it's `1b`.

### 9.3.3.2 `i` in `where` (Paging)

```q
q)select from t where i within 1 2     / rows 1 to 2, inclusive
c1 c2 c3
---------
b  20 2.2
c  30 3.3
q)lo:1; hi:2
q)select from t where i within (lo;hi) / variables: use (lo;hi), not lo hi
```

- `lo hi` with variables would be juxtaposition (function application), not a list. Use the general list `(s;e)`.

### 9.3.3.3 Multiple Where Subphrases

```q
q)select from sp where s=`s1, qty>200
s  p  qty
---------
s1 p1 300
s1 p3 400
s1 p5 400
```

- Commas mean **AND**, but they're **sequential**. The second test runs only on the rows that passed the first. `(s=`s1) & qty>200` gives the same rows, but tests every row on both conditions.
- **Put the most selective filter first.** For example, `where date=2015.01.15, sym=`aapl` cuts the rows down immediately. The book's timing went from 15 ms to under 1 ms just by reordering.

### 9.3.3.4 Nested (String) Columns in `where`

```q
q)t:([] f:1.1 2.2 3.3; s:("abc"; enlist "d"; "ef"))
q)select from t where s="ef"       / = is atomic: compares lists of different lengths
'length
q)select from t where s~"ef"       / ~ compares the WHOLE column to "ef" → one 0b
f s
---
q)select from t where s~\:"ef"     / ~ each left: compare EACH row with "ef"
f   s
--------
3.3 "ef"
q)select from t where s like "ef"  / like is per row, and faster
f   s
--------
3.3 "ef"
```

- A string column is a nested column (a list of char lists). That's why symbols are preferred for categorical data.

### 9.3.3.5 `fby` in `where` (Filter by a Group Aggregate)

**The problem:** "the heaviest part **in each city**". SQL needs `HAVING`, a subquery or a window function. q has `fby`:

```q
q)select from p where weight=(max;weight) fby city
p | name  color weight city
--| -------------------------
p2| bolt  green 17     paris
p3| screw blue  17     rome
p6| cog   red   19     london
```

```
(max; weight) fby city
   ↑ aggregate  ↑ column  ↑ group by
→ for each row: max weight of THAT row's city
   london rows → 19, paris rows → 17, rome row → 17
→ weight=that → keeps the max row of each city
```

- `fby` returns **one value per row** (the group's aggregate, repeated), so it lines up with the column. It's like SQL's `MAX(weight) OVER (PARTITION BY city)`.
- To group by several columns, use an anonymous table: `(max;px) fby ([] sym; ex)`.

### 9.3.4 Grouping and Aggregation

In SQL, `GROUP BY` **forces** you to aggregate. In q, grouping and aggregating are **independent**, so you can do either without the other.

### 9.3.4.1 Aggregation without Grouping

```q
q)select total:sum qty, mean:avg qty from sp
total mean
--------------
3100  258.3333
```

- With no `by`, an aggregate collapses the whole column, giving a one-row table.

### 9.3.4.2 Grouping without Aggregation

```q
q)t:([] c1:`a`b`a`b`c; c2:10 20 30 40 50)
q)t[`c2] group t[`c1]          / what by does underneath
a| 10 30
b| 20 40
c| ,50
q)select c2 by c1 from t       / keyed table with a NESTED column
c1| c2
--| -----
a | 10 30
b | 20 40
c | ,50
q)ungroup select c2 by c1 from t   / flattens it back (sorted by c1, not the original order)
c1 c2
-----
a  10
a  30
b  20
b  40
c  50
q)`p xgroup sp                 / group by p; every other column becomes nested
p | s              qty
--| -------------------------
p1| s1 s2          300 300
p2| s1 s2 s3 s4    200 400 200 200
p3| ,s1            ,400
p4| s1 s4          200 300
p5| s4 s1          100 400
p6| ,s1            ,100
```

- `by` without an aggregate collects each group's values into a list, like pandas `df.groupby('c1')['c2'].apply(list)`.
- The result is a **keyed table**, keyed by the `by` columns.
- `ungroup` reverses it. `xgroup` is the same as `select ... by` on all the other columns.

### 9.3.4.3 Grouping with Aggregation

```q
q)select sum c2 by c1 from t
c1| c2
--| --
a | 40
b | 60
c | 50
q)select total:sum qty, n:count i by s from sp     / several aggregates
s | total n
--| -------
s1| 1600  6
s2| 700   2
s3| 200   1
s4| 600   3
q)select total:sum qty by s, p from sp             / several by → a compound key
q)select n:count i by 100 xbar qty from sp         / a computed by: buckets of 100
qty| n
---| -
100| 2
200| 4
300| 3
400| 3
q)select by s from sp                              / empty select → the LAST row of each group
s | p  qty
--| ------
s1| p5 400
s2| p2 400
s3| p2 200
s4| p4 300
```

- `count i` = rows per group (SQL `COUNT(*)`).
- Don't repeat the `by` columns in the select phrase. They're already the key.
- `xbar` rounds down to a bucket: `100 xbar 250` → `200`. The classic use is time bars: `select avg px by 5 xbar time.minute from trades`.
- `select by s from sp` is a common q idiom for "the latest record per key".

### 9.4 The `exec` Template

Same syntax as `select`, but it returns **lists or dictionaries**, not a table.

```q
q)t:([] name:`a`b`c`d`e; state:`NY`FL`OH`NY`HI)
q)exec name from t                    / one column → a plain list
`a`b`c`d`e
q)exec name, state from t             / several → a dictionary (column name → list)
name | a  b  c  d  e
state| NY FL OH NY HI
q)exec name, distinct state from t    / lengths can differ (5 vs 4)
name | a  b  c  d  e
state| NY FL OH HI
q)select name, distinct state from t  / a table needs equal lengths
'length
q)exec name from t where state in `NY`HI
`a`d`e
```

- `select c from t` is a 1-column **table**. `exec c from t` is the **list**. In pandas, it's `df[['c']]` vs `df['c'].values`.

### 9.5 The `update` Template

### 9.5.1 Basic `update`

```q
q)t:([] c1:`a`b`c; c2:10 20 30)
q)update c1:`x`y`z from t              / replace a column
c1 c2
-----
x  10
y  20
z  30
q)update c3:100 from t                 / a new column; an atom fills every row
c1 c2 c3
---------
a  10 100
b  20 100
c  30 100
q)update c2:c2+100 from t where c1<>`a / only the matching rows change
c1 c2
------
a  10
b  120
c  130
q)update c3:`new from t where c2>15    / a NEW column + where → null in the other rows
c1 c2 c3
----------
a  10
b  20 new
c  30 new
q)update c2:42 43 from t where c2>15   / a list must match the number of selected rows (2)
c1 c2
-----
a  10
b  42
c  43
q)update c2:0 from `t                  / by NAME → modifies t in place
`t
```

- By value (`from t`) returns a modified **copy**, and `t` is unchanged. By name (`` from `t ``) changes `t`.
- The atom in `update c3:100` fills the existing rows only. It's **not** a default for rows added later.
- When updating an existing column on only some rows, the type must match: `update c2:1.5 from t where ...` gives `'type`.

### 9.5.2 `update` with `by`

```q
q)update avg weight by city from p      / an aggregate → every row gets its GROUP's value
p | name  color weight city
--| -------------------------
p1| nut   red   15     london
p2| bolt  green 14.5   paris
p3| screw blue  17     rome
p4| screw red   15     london
p5| cam   blue  14.5   paris
p6| cog   red   15     london
q)update cumqty:sums qty by s from sp   / a uniform function → runs WITHIN each group
s  p  qty cumqty
----------------
s1 p1 300 300
s1 p2 200 500
s1 p3 400 900
s1 p4 200 1100
s4 p5 100 100
s1 p6 100 1200
s2 p1 300 300
s2 p2 400 700
s3 p2 200 200
s4 p2 200 300
s4 p4 300 600
s1 p5 400 1600
```

- This is SQL's window functions: `AVG(weight) OVER (PARTITION BY city)` and `SUM(qty) OVER (PARTITION BY s ORDER BY row)`. In pandas it's `groupby().transform(...)` and `groupby().cumsum()`.
- Unlike `select ... by`, the rows stay in their **original order** and the result is not keyed.

### 9.6 The `delete` Template

```q
q)t:([] c1:`a`b`c; c2:10 20 30)
q)delete c1 from t                 / delete a COLUMN
c2
--
10
20
30
q)delete from t where c2>15        / delete ROWS
c1 c2
-----
a  10
q)delete from `t where c2=30       / by name → in place
`t
```

- Delete either **columns** (list them, no `where`) or **rows** (`where`, no columns). You can't do both in one statement.
- **`from t` vs ``from `t``:** `from t` (by value) returns a **new table**, and `t` is unchanged, like a preview. ``from `t`` (by name) changes `t` itself and returns `` `t ``. To keep a by-value result: `t:delete from t where ...`. The same rule applies to `update` and `upsert`.

### 9.7 Sorting

There's no `ORDER BY` inside `select`. Sort the table afterwards (or use `select[>c]`, 9.3.2.4).

```q
q)t:([] c1:`a`b`c`a; c2:20 10 40 30)
q)`c2 xasc t                   / ascending by c2
c1 c2
-----
b  10
a  20
a  30
c  40
q)`c1`c2 xasc t                / by c1, then c2 for ties
c1 c2
-----
a  20
a  30
b  10
c  40
q)`c1`c2 xdesc t               / descending
c1 c2
-----
c  40
b  10
a  30
a  20
q)`c1 xasc `c2 xdesc t         / MIXED: c1 ascending, c2 descending
c1 c2
-----
a  30
a  20
b  10
c  40
q)`c2 xasc `t                  / by name → sorts t in place
`t
```

- **Mixed sort trick:** sorts are **stable** (equal items keep their order). So sort by the **secondary** key first, then the **primary**. Read right to left: first `xdesc` by c2, then `xasc` by c1, which keeps the c2 order within each c1.
- `xasc` puts `` `s# `` on the first sort column.

### 9.8 Renaming and Rearranging Columns

```q
q)t:([] c1:`a`b`c; c2:10 20 30; c3:1.1 2.2 3.3)
q)`new1`new2 xcol t            / renames the LEFTMOST columns, in order
new1 new2 c3
------------
a    10   1.1
b    20   2.2
c    30   3.3
q)`c3 xcols t                  / moves the listed columns to the FRONT
c3  c1 c2
---------
1.1 a  10
2.2 b  20
3.3 c  30
q)`c3`c2 xcols t
c3  c2 c1
---------
1.1 10 a
2.2 20 b
3.3 30 c
```

- To rename a column that isn't leftmost, rebuild the whole name list: ``@[cols t; where cols[t]=`c3; :; `new3] xcol t``. Newer versions also accept a dictionary: ``(enlist[`c3]!enlist`new3) xcol t``.
- `xcols` doesn't work on a keyed table (unkey it with `0!` first).

### 9.9 Joins

| Join | q | SQL / pandas | Keeps |
|---|---|---|---|
| implicit (foreign key) | `fk.col` | `JOIN` on a declared FK | every row of the table |
| left join | `t lj kt` | `LEFT JOIN` / `merge(how='left')` | every row of `t` |
| inner join | `t ij kt` | `INNER JOIN` (first match per key) | only matching rows |
| equi-join | `ej[cols;t1;t2]` | `INNER JOIN` (all matches) | only matching rows |
| plus join | `t pj kt` | left join that **adds** the values | every row of `t` |
| union join | `t1 uj t2` | `UNION` with mixed columns / `pd.concat` | all rows |
| as-of join | `aj[cols;t;q]` | "last value at or before" / `merge_asof` | every row of `t` |
| window join | `wj[w;cols;t;(q;...)]` | aggregate over a time window | every row of `t` |

**The rule for `lj`, `ij` and `pj`:** the **right** table must be **keyed**, and its key columns are matched against same-named columns on the left.

### 9.9.1 Implicit Join (Foreign Keys)

```q
q)select sname:s.name, qty from sp      / follow the foreign key sp.s → s.name
sname qty
---------
smith 300
smith 200
smith 400
smith 200
clark 100
smith 100
jones 300
jones 400
blake 200
clark 200
clark 300
smith 400
q)select sname:s.name, pname:p.name, qty from sp   / two foreign keys at once
```

- `s.name` means "take this row's `s` key, look it up in table `s`, and get `name`". It's like an ORM: `shipment.supplier.name`.
- Chains work too, for example `s.eid.currency`: foreign key → foreign key → column.

### 9.9.2 Ad hoc Left Join `lj`

```q
q)t:([] k:1 2 3 4; c:10 20 30 40)
q)kt:([k:2 3 4 5]; v:200 300 400 500)
q)t lj kt
k c  v
--------
1 10
2 20 200
3 30 300
4 40 400
```

```
t:   k=1 2 3 4         kt key:  2 3 4 5
              ↓ look up each k in kt
v:     null 200 300 400       (k=1 not in kt → null; k=5 is never used)
```

- Every row of `t` is kept, in its order. A missing match gives a null.
- **Same-named non-key column:** `kt`'s value **overwrites** `t`'s (upsert semantics):

```q
q)([] k:1 2 3 4; v:10 20 30 40) lj kt
k v
-----
1 10
2 200
3 300
4 400
```

- If the left table already has a foreign key to `kt`, `lj` uses it. Otherwise it builds the link by column name.

### 9.9.3 Column Lookup

```q
q)kt:([k1:2 3 4 5]; v:2.2 3.3 4.4 5.5)
q)select c, v:kt[([] k1:k); `v] from t     / index the keyed table with a table of keys
c  v
------
10
20 2.2
30 3.3
40 4.4
```

- This is a "join" for one column, without `lj`. The key column names differ (`k` vs `k1`), so build `([] k1:k)` to rename.

### 9.9.4 Ad hoc Inner Join `ij`

```q
q)kt:([k:2 3 4 5]; v:200 300 400 500)
q)t ij kt
k c  v
--------
2 20 200
3 30 300
4 40 400
```

- Only the rows of `t` whose key is in `kt` (k=1 is dropped).

### 9.9.5 Equi-join `ej`

```q
q)t1:([] k:1 2 3 4; c:10 20 30 40)
q)t2:([] k:2 2 3 4 5; c:200 222 300 400 500; v:2.2 22.22 3.3 4.4 5.5)
q)ej[`k; t1; t2]
k c   v
-----------
2 200 2.2
2 222 22.22
3 300 3.3
4 400 4.4
```

- `ej` is like `ij`, but the right table is **not keyed** and **all** matches are returned. k=2 matches twice → 2 rows, just like SQL's `INNER JOIN`.
- The join columns are given as a symbol list (the first argument). Duplicate columns (`c`) take the right table's value.

### 9.9.6 Plus Join `pj`

```q
q)t:([] k:`a`b`c; a:100 200 300; b:10. 20. 30.; c:1 2 3)
q)kt:([k:`a`b] a:10 20; b:1.1 2.2)
q)t pj kt
k a   b    c
------------
a 110 11.1 1
b 220 22.2 2
c 300 30   3
```

- Like `lj`, but matching numeric columns are **added** instead of overwritten. Missing matches add 0. It's handy for combining positions or totals.

### 9.9.7 Union Join `,` and `uj`

```q
q)t1:([] c1:`a`b; c2:1 2)
q)t2:([] c1:`c`d; c2:3 4)
q)t1,t2                        / same columns → just append
c1 c2
-----
a  1
b  2
c  3
d  4
q)t3:([] c1:`e`f`g; c2:50 60 70; c3:5.5 6.6 7.7)
q)t1,t3                        / different columns
'mismatch
q)t1 uj t3                     / union of the columns; missing values → null
c1 c2 c3
---------
a  1
b  2
e  50 5.5
f  60 6.6
g  70 7.7
q)kt1:([k:1 2 3] v1:`a`b`c; v2:10 20 30)
q)kt2:([k:3 4] v2:300 400; v3:3.3 4.4)
q)kt1 uj kt2                   / keyed: rows with the same key are UPSERTED
k| v1 v2  v3
-| -----------
1| a  10
2| b  20
3| c  300 3.3
4|    400 4.4
```

- `uj` is like `pd.concat` with different columns.
- **Tip:** `uj` is expensive. If the tables have the same columns, use `,` (or `raze` for a list of tables).

### 9.9.8 As-of Joins `aj`, `aj0`, `asof`

**The question:** for each trade, what was the **latest quote at or before** that time? This is the most important join in finance.

```q
q)t:([] ti:10:01:01 10:01:03 10:01:04; sym:`msft`ibm`ge; qty:100 200 150)
q)q:([] ti:10:01:00 10:01:01 10:01:01 10:01:02; sym:`ibm`msft`msft`ibm; px:100 99 101 98)
q)aj[`sym`ti; t; q]            / match sym exactly, then the latest ti <= the trade's ti
ti       sym  qty px
--------------------
10:01:01 msft 100 101
10:01:03 ibm  200 98
10:01:04 ge   150
```

```
trade msft 10:01:01 → msft quotes at/before: 10:01:01 99, 10:01:01 101 → LAST one = 101
trade ibm  10:01:03 → ibm quotes at/before:  10:01:00 100, 10:01:02 98 → latest = 98
trade ge   10:01:04 → no ge quotes → null
```

```q
q)aj0[`sym`ti; t; q]           / the same, but ti shows the QUOTE's time
ti       sym  qty px
--------------------
10:01:01 msft 100 101
10:01:02 ibm  200 98
10:01:04 ge   150
q)q asof `sym`ti!(`ibm; 10:01:03)   / a single lookup → the remaining columns
px| 98
```

- The **last** column in the list (`ti`) is the "as-of" column. The others (`sym`) must match exactly.
- The right table should be sorted by time within each sym (in practice: `` `g# `` or `` `p# `` on sym).
- `aj` keeps the left table's time. `aj0` shows the matched right-table time.
- In pandas it's `pd.merge_asof(t, q, on='ti', by='sym')`.

It works for any "what was true at that time" question, not only quotes:

```q
q)promotions:([] name:`nuba`devi`nuba`devi`nuba; dt:2000.01.01 2005.02.14 2010.02.01 2012.08.12 2015.11.01; title:`associate`analyst`director`cfo`retired)
q)events:([] name:`nuba`devi; dt:2009.07.04 2015.12.01)
q)aj[`name`dt; events; promotions]   / each person's title on the event date
name dt         title
-------------------------
nuba 2009.07.04 associate
devi 2015.12.01 cfo
```

### 9.9.9 Window Join `wj`, `wj1`

**The question:** for each trade, aggregate the quotes in a **time window around it** (e.g. 2 seconds before to 1 second after).

```q
q)t:([] sym:3#`aapl; time:09:30:01 09:30:04 09:30:08; price:100 103 101)
q)q:([] sym:8#`aapl; time:09:30:01+(til 5),7 8 9; ask:101 103 103 104 104 103 102 100; bid:98 99 102 103 103 100 100 99)
q)w:-2 1+\:t `time             / windows: [time-2s, time+1s] for each trade
q)w
09:29:59 09:30:02 09:30:06
09:30:02 09:30:05 09:30:09
q)c:`sym`time                  / match sym, window on time
q)wj[w; c; t; (q; (::;`ask); (::;`bid))]      / (::) = collect the raw values
sym  time     price ask             bid
----------------------------------------------------
aapl 09:30:01 100   101 103         98 99
aapl 09:30:04 103   103 103 104 104 99 102 103 103
aapl 09:30:08 101   104 103 102     103 100 100
q)wj[w; c; t; (q; (max;`ask); (min;`bid))]    / aggregate within each window
sym  time     price ask bid
---------------------------
aapl 09:30:01 100   103 98
aapl 09:30:04 103   104 99
aapl 09:30:08 101   104 100
q)wj1[w; c; t; (q; (::;`ask); (::;`bid))]     / only quotes INSIDE the window
sym  time     price ask     bid
-----------------------------------
aapl 09:30:01 100   101 103 98 99
aapl 09:30:04 103   103 103 104 104 99 102 103 103
aapl 09:30:08 101   103 102 100 100
```

- `w` is two lists: the window **starts** and **ends**, one pair per trade.
- `-2 1+\:t`time`: `+\:` is each left, so `-2+times` and `1+times` give the 2 lists.
- **`wj` vs `wj1`:** `wj` also includes the quote **prevailing at the window start** (the last one before it). For the third trade that's the 09:30:05 quote (ask 104), even though it's before 09:30:06. `wj1` only uses quotes strictly inside the window.
- Each aggregation is a pair `(function; column)`.

### 9.10 Parameterized Queries

Any function that contains a query is a "stored procedure":

```q
q)t:([] c1:`a`b`c; c2:10 20 30)
q)proc:{[sc] select from t where c2>sc}
q)proc 15
c1 c2
-----
b  20
c  30
q)proc2:{[nms;sc] select from t where c1 in nms, c2>sc}
q)proc2[`a`c; 15]
c1 c2
-----
c  30
q)proc3:{[t;nms;delta] update c2+delta from t where c1 in nms}   / the table as a parameter too
q)proc3[t; `a`b; 100]
c1 c2
------
a  110
b  120
c  30
q)procf:{[cs] cs#t}            / choosing COLUMNS: use # (or the functional form)
q)procf `c1
c1
--
a
b
c
```

- **Declare parameters explicitly** (`{[sc] ...}`). Inside a query, implicit `x`/`y`/`z` can be confused with column names.
- **Column names can't be parameters** in the template (`select col from t` takes `col` literally). Use `#` or the functional form (9.12).
- Don't build queries as strings with `value "select ..."`. It's slow and open to injection, like SQL string concatenation.

### 9.11 Views

```q
q)t:([] c1:`a`b`c; c2:10 20 30)
q)u:select from t where c2>15     / a normal assignment: a SNAPSHOT computed now
q)v::select from t where c2>15    / :: at the top level = a VIEW, recomputed when used
q)update c2:15 from `t where c1=`b
`t
q)u                               / still the old result
c1 c2
-----
b  20
c  30
q)v                               / recomputed on the new t
c1 c2
-----
c  30
q)view `v                         / the view's definition
"select from t where c2>15"
q)views `.                        / all views in the root namespace
,`v
```

- A view is like an SQL `VIEW`, or a spreadsheet formula. It's recomputed lazily, only when used and only if what it depends on changed.
- `::` here (top level, global) means "define a view". Inside a function it means global assignment (6.5). Same symbol, different context.

### 9.12 Functional Forms

Every template has a function form. You use it when **column names or conditions come from variables**, which the template syntax can't do.

| Template | Functional form |
|---|---|
| `select` | `?[t; c; b; a]` |
| `exec` | `?[t; c; b; a]` (with `b` and `a` in another shape) |
| `update` | `![t; c; b; a]` |
| `delete` | `![t; c; 0b; a]` |

- `t` is the table (or its name), `c` the **c**onstraints (where), `b` the **b**y, and `a` the **a**ggregates (the columns).
- Each expression is a **parse tree**: `(function; arg1; arg2)` with columns as **symbols**: `c2>15` → `(>; `c2; 15)`.
- **Gotcha:** a literal symbol must be `enlist`ed, or q thinks it's a column name: `c1=`a` → ``(=; `c1; enlist `a)``.
- Not sure of the shape? Use `parse` to see it: `parse "select c1 from t where c2>15"`.

### 9.12.1 Functional `select`

```q
q)t:([] c1:`a`b`c; c2:10 20 30; c3:1.1 2.2 3.3)
q)?[t; (); 0b; ()]                                   / select from t
q)?[t; (); 1b; ()]                                   / select distinct from t
q)?[t; enlist (>;`c2;15); 0b; `c1`c3!`c1`c3]         / select c1, c3 from t where c2>15
c1 c3
------
b  2.2
c  3.3
q)?[t; (); (enlist `c1)!enlist `c1; (enlist `tot)!enlist (sum;`c2)]   / select tot:sum c2 by c1 from t
c1| tot
--| ---
a | 10
b | 20
c | 30
q)col:`c2                                            / NOW a column name can be a variable
q)?[t; enlist (>;col;15); 0b; (enlist col)!enlist col]
```

- `c` is a **list** of conditions (one per where subphrase), hence `enlist (>;`c2;15)` for a single one.
- `b`: `0b` = no grouping, `1b` = distinct, or a dictionary from by-name to expression.
- `a`: `()` = all columns, or a dictionary from result name to expression.
- `select[n]` adds a fifth argument: `?[t; (); 0b; (); 2]`.

### 9.12.2 Functional `exec`

```q
q)?[t; (); (); `c1]                    / exec c1 from t → a list
`a`b`c
q)?[t; (); (); `c1`c2!`c1`c2]          / exec c1, c2 from t → a dictionary
c1| a  b  c
c2| 10 20 30
q)?[t; (); `c1; (sum;`c2)]             / exec sum c2 by c1 from t
a| 10
b| 20
c| 30
```

- For `exec`, `b` is `()` (not `0b`), or a **symbol** for the by-column.

### 9.12.3 Functional `update`

```q
q)![t; enlist (>;`c2;15); 0b; (enlist `c2)!enlist (+;`c2;100)]   / update c2:c2+100 from t where c2>15
c1 c2  c3
----------
a  10  1.1
b  120 2.2
c  130 3.3
q)![`t; (); 0b; (enlist `c3)!enlist (*;2;`c3)]                   / by name → in place
`t
```

### 9.12.4 Functional `delete`

```q
q)![t; enlist (=;`c1;enlist `a); 0b; `symbol$()]   / delete from t where c1=`a  (ROWS: a = empty symbol list)
c1 c2 c3
---------
b  20 2.2
c  30 3.3
q)![t; (); 0b; enlist `c3]                         / delete c3 from t  (COLUMNS: c = ())
c1 c2
-----
a  10
b  20
c  30
```

- Give **either** `c` (rows) **or** `a` (columns). The other must be empty. This is the same rule as 9.6.

### 9.13 Examples

### 9.13.1 The `trades` Table

A function that generates `sz` random trades:

```q
mktrades:{[tickers; sz]
  dt:2015.01.01+sz?31;
  tm:sz?24:00:00.000;
  sym:sz?tickers;
  qty:10*1+sz?1000;
  px:90.0+(sz?2001)%100;
  t:([] dt; tm; sym; qty; px);
  t:`dt`tm xasc t;
  t:update px:6*px from t where sym=`goog;
  t:update px:2*px from t where sym=`ibm;
  t}
trades:mktrades[`aapl`goog`ibm; 10000000]
```

- `([] dt; tm; sym; ...)` with no `:` makes a column from each variable, using its name.
- `sz?31` gives `sz` random ints below 31; `sz?24:00:00.000` gives random times.
- The data is random, so your numbers will differ from the book's.

### 9.13.2 The `instrument` Table

```q
instr:([sym:`symbol$()] name:`symbol$(); industry:`symbol$())
`instr upsert (`ibm; `$"International Business Machines"; `$"Computer Services")
`instr upsert (`msft; `$"Microsoft"; `$"Software")
`instr upsert (`goog; `$"Google"; `$"Search")
`instr upsert (`aapl; `$"Apple"; `$"Electronics")
update `instr$sym from `trades       / make trades.sym a foreign key into instr
```

- After this, `sym.name` and `sym.industry` work in queries on `trades` (an implicit join).

### 9.13.3 Basic Queries

```q
q)count trades                                       / rows
q)select count i from trades                         / the same, as a table
q)exec count i from trades
q)select count i by sym from trades                  / rows per sym (keyed)
q)() xkey select count i by sym from trades          / unkeyed
q)select from trades where dt=2015.01.15, sym=`aapl  / most selective first
q)select from trades where sym=`goog, tm within 12:00:00 13:00:00   / within is inclusive
q)select lo:min px, hi:max px by sym.name from trades               / via the foreign key
q)select totq:sum qty, avgq:avg qty by sym from trades where sym in `ibm`goog
q)favg:{(sum x*1+til ctx)%ctx*ctx:count x}          / a custom aggregate: later prices weigh more
q)select favgpx:favg px by sym from trades
```

- Any function that turns a list into an atom works as an aggregate in `select ... by`, not only the built-ins.
- `favg` uses `ctx` before it's assigned on the same line. That's fine because q evaluates right to left.

**`favg` explained:** `favg(x) = (1·x₁ + 2·x₂ + ... + n·xₙ) / n²`

```
ctx:count x        1. n = the number of items      (the right side of % runs first)
ctx*ctx            2. n*n                          ← the divisor
1+til ctx          3. weights 1 2 3 ... n
x*1+til ctx        4. each price × its position
sum ...            5. add them up, then % (divide) by n*n
```

```q
q)favg 10 20 30            / (1*10 + 2*20 + 3*30) % 3*3 = 140 % 9
15.55556
q)favg 5 5 5 5             / NOT a real average: all 5s → 3.125
3.125
q)1 2 3 wavg 10 20 30      / a real weighted average divides by the sum of the weights (6)
23.33333
```

- The book calls it a "funny" average on purpose. The point is that **any** list → atom function works as an aggregate. The maths doesn't matter.
- `ctx*ctx:count x` assigns in the middle of an expression, like Python's walrus: `n * (n := len(x))`.

### 9.13.4 Meaty Queries

```q
q)select vwap:qty wavg px by dt from trades where sym=`ibm      / volume-weighted average price per day
q)select from trades where px=(max;px) fby sym                  / the record-high trade(s) per sym
q)select max px-mins px by sym from trades                      / the max "buy low, sell high" profit
q)dntrades:select dt,tm,qty,px by sym from trades               / nested: one row per sym
q)dntrades~`sym xasc `sym xgroup trades
1b
q)select sym, vwap:qty wavg' px from dntrades                    / wavg' = wavg on each row's lists
```

- `qty wavg px` = `sum(qty*px) % sum qty`, the VWAP.
- `px-mins px`: `mins` = the running minimum, so each price minus the lowest price so far = the profit if you'd bought at that low. `max` of that is the best possible trade.
- `wavg'` = `wavg` with each (`'`) on nested columns. It's the same idea as 8.7.2.

### 9.13.5 Excursion: Pivot Table

The book builds a `dopivot` function step by step, turning rows into columns (like Excel pivot tables or pandas `pivot_table`). For example, one row per date and one column per sym:

```q
q)t:([] date:2015.01.01 2015.01.01 2015.01.02 2015.01.02; sym:`ibm`msft`ibm`msft; qty:100 200 300 400)
q)P:asc exec distinct sym from t           / the values that become the new column names
q)exec P#(sym!qty) by date:date from t     / each date: a dictionary sym→qty, restricted to P
date      | ibm msft
----------| --------
2015.01.01| 100 200
2015.01.02| 300 400
```

- `exec ... by` gives a dictionary per group. `P#` makes every group have the same keys in the same order. A dictionary whose values are conforming dictionaries is a keyed table.
- The full `dopivot` generalizes this. It adds the aggregate function, a `where` filter (built with `parse`), compound keys and safe column names: `dopivot[t; sum; ""; `date; `sym; `qty]`.

## 10. Execution Control

Normally q runs expressions in sequence, right to left. This chapter covers branching, loops, early return, errors (try/catch), debugging and scripts.

**The big rule:** good q code rarely needs loops or `if`. Vector operations (whole lists at once) are cleaner and much faster. The constructs below exist for the cases where you really need them.

- **Gotcha (`'branch`):** `$`, `?`, `if`, `do` and `while` compile to jumps with a limited distance (about 255 bytecodes). A very long branch body gives a `'branch` error. Fix it by moving code into separate functions.

### 10.1 Control Flow

### 10.1.1 Basic Conditional Evaluation `$[c; t; f]`

It's the ternary operator: `c ? t : f` in Java, `t if c else f` in Python.

```q
q)$[1b;42;9*6]
42
q)$[0b;42;9*6]
54
q)$[1b;a:42;b:43]       / only the chosen branch runs...
42
q)a
42
q)b                     / ...so b was never assigned
'b
q)z:0
q)$[z=0;1.1;-1.1]
1.1
q)$[z;-1.1;1.1]         / 0 counts as false, any non-zero as true
1.1
q)v:0N
q)$[v;`isnull;`notnull] / an int null counts as TRUE (it's not zero)!
`isnull
q)$[null v;`isnull;`notnull]   / the right way to test for null
`isnull
```

- **Short-circuit:** only the chosen branch is evaluated.
- **No scope:** `[...]` doesn't create a block scope. A variable assigned inside a branch stays after it (like Python, unlike Java).
- `$[...]` always **returns a value**, so keep both branches the same type.
- **Gotcha:** a float null (`0n`) as the condition gives `'type`. Don't rely on nulls as conditions; use `null x`.

### 10.1.2 Extended Conditional Evaluation

**Several expressions per branch:** wrap them in `[...]`. The last one is the result.

```q
q)v:42
q)$[v=42; [a:6;b:7;`Everything]; [a:`Life;b:`the;c:`Universe;a,b,c]]
`Everything
q)$[v=43; [a:6;b:7;`everything]; [a:`Life;b:`the;c:`Universe;a,b,c]]
`Life`the`Universe
```

**if / else if / else:** keep adding condition-result pairs. The last item on its own is the else.

```q
q)a:0
q)$[a=0;`zero; a>0;`pos; `neg]
`zero
q)a:42
q)$[a=0;`zero; a>0;`pos; `neg]
`pos
q)a:-42
q)$[a=0;`zero; a>0;`pos; `neg]
`neg
```

```
$[ a=0 ; `zero ;      if a=0       → `zero
   a>0 ; `pos  ;      else if a>0  → `pos
         `neg  ]      else         → `neg
```

- The conditions are tested in order, and it stops at the first true one.
- q has no `switch`. Use a dictionary instead: ``(`a`b`c!1 2 3) x``.

### 10.1.3 Vector Conditional Evaluation `?[vb; t; f]`

`$` picks **one** branch. `?[...]` picks **item by item** using a boolean list. It's like numpy's `np.where(cond, a, b)`.

```q
q)L:til 10
q)?[0<>L mod 3; L; 42]           / keep L where it isn't divisible by 3, otherwise 42
42 1 2 42 4 5 42 7 8 42
q)t:([] c1:1.1 2.2 3.3; c2:10 20 30; c3:100 200 300)
q)update mix:?[c1>2.0; c3; c2] from t     / per row: c3 if c1>2.0, else c2
c1  c2 c3  mix
--------------
1.1 10 100 10
2.2 20 200 200
3.3 30 300 300
q)update band:?[c2 within 5 15; 1; ?[c2 within 16 25; 2; 3]] from t   / nest it for if/else-if
c1  c2 c3  band
---------------
1.1 10 100 1
2.2 20 200 2
3.3 30 300 3
```

- **Both branches are always fully computed** (no short-circuit), then items are picked.
- The branches must be the same type: atoms or lists of the same length as `vb`.
- It's the vector version of SQL's `CASE WHEN`, so it's great inside `update` and `select`.

| | `$[c; t; f]` | `?[vb; t; f]` |
|---|---|---|
| Condition | one atom | a boolean **list** |
| Picks | one whole branch | item by item |
| Evaluates | only the chosen branch | both branches |
| Extended forms | yes | no (nest it instead) |

### 10.1.4 `if`

```q
q)a:42
q)b:98.6
q)if[a=42;x:6;y:7;b:a*b]     / if a=42, run all the expressions after the condition
q)x
6
q)y
7
q)b
4141.2
```

- It's a **statement**: it returns nothing, so you can't use its result. There's **no else** (use `$` for that).
- Real use: checking arguments at the start of a function, `if[x<0; '"negative"]` (10.1.7).

### 10.1.5 `do` (repeat n times)

```q
q)n:5
q)do[-1+f:r:n; r*:f-:1]      / factorial, the slow way: "do not do this!"
q)r
120
q)prd 1+til 5                / the q way: a vector operation
120
q)\t v*v:til 1000000         / time in ms
q)\t:100 v*v:til 1000000     / run it 100 times and time the total (replaces do for timing)
```

- `do[n; e1; e2; ...]` runs the expressions `n` times, like Java's `for (int i=0; i<n; i++)`.
- **Reading `do[-1+f:r:n; r*:f-:1]`:** an assignment returns its value, so `-1+f:r:n` sets `r=5` and `f=5` and gives the count 4. The body `r*:f-:1` is `f -= 1; r *= f`. Trace: r = 5 → 20 → 60 → 120 → 120.
- The book's advice: **don't**. Use vector operations or the iterators (`/`, `\`, `each`). The old use for timing is now `\t:n`.

### 10.1.6 `while`

```q
q)f:r:n:5
q)while[f-:1;r*:f]           / "do not do this either!"
q)r
120
```

- `f-:1` decrements `f` and returns the new value. The loop runs while it's non-zero: f = 4, 3, 2, 1.
- Like Java's `while (--f != 0) r *= f;`. Trace: r = 5 → 20 → 60 → 120 → 120. **Danger:** if `f` starts at 0 or below, it never reaches 0, so the loop runs forever.
- The author says he has **never** used `while` in real code.

### 10.1.7 Return `:` and Signal `'`

```q
q)f:{0N!"Begin"; a:x; b:y; :a*b; "End"}    / :value = return early
q)f[6;7]
"Begin"
42                                          / "End" is never reached
q)g:{0N!"Begin"; a:x; b:y; '"End"; c:b}     / 'message = throw an error
q)g[6;7]
"Begin"
'End
```

| q | Java | Python |
|---|---|---|
| `:x` (empty assignment) | `return x;` | `return x` |
| `'"msg"` or `` '`msg `` | `throw new Exception("msg")` | `raise Exception("msg")` |

- `:a*b` is an "empty assignment" (no name before the `:`), which means **return**. Without it, a function returns its **last** expression, so `f` would return `"End"`.
- `0N!x` prints `x` and passes it through (a debug print).
- `'` followed by a string or symbol **throws**. Without a message, `f'` is the **each** iterator instead.
- A signal travels up the call stack until it's caught (10.1.8) or reaches the console.
- Typical use, a guard clause: `if[a<50; '"Bad a"];`.

### 10.1.8 Protected Evaluation (try/catch)

```q
q)s:"6*7"
q)@[value; s; show]          / try: value s,  catch: show the error
42
q)s:"6*`7"
q)@[value; s; show]          / error → the handler gets the error STRING
"type"
q)prod:{x*y}
q).[prod; (6;7); show]       / . is for functions with several arguments
42
q).[prod; (6;`7); show]
"type"
```

| Form | For | Python |
|---|---|---|
| `@[f; arg; handler]` | a unary function | `try: f(arg) except e: handler(e)` |
| `.[f; (a1;a2;...); handler]` | a function with several arguments | `try: f(a1, a2) except e: handler(e)` |

- It's the same `@` and `.` as general application (6.8), with a third argument added for errors.
- The handler gets the error message as a **string** (`"type"`). It can be a function, or just a value to return, e.g. `@[value; s; 0N]`.
- If the handler itself fails, the whole call fails.
- **Security:** `value` on a string from a user runs **any** code (like Python's `eval`). Don't do it in production.

### 10.2 Debugging

q has no debugger with breakpoints or stepping. The trick is to put an **undefined name** in the function, so it stops there with an error:

```q
q)f:{a:x*x; b:y*y; break; a+b}   / break isn't defined → stops here
q)f[3;4]
'break
q))x                              / q)) = suspended INSIDE f: you can look at its locals
3
q))a
9
q))b
16
q))a+b
25
q)):a+b                           / :value = resume and return that value
25
q)                                / or \ = abort (one ) is removed each time)
```

- The extra `)` in `q))` means "suspended inside a function". Use `\` to leave it (you saw this in 6.5).
- A reusable breakpoint: `breakpoint:{break}`, then call `breakpoint[]` wherever you want to stop.
- To step through code, copy and paste it into the console one line at a time.

**`zs`: inspect a function's context.** `value f` shows a function's internals:

```q
q)zs:{`d`P`L`G`D!(system"d"),v[1 2 3],enlist last v:value x}
q)b:7
q)f:{a:6; x+a*b}
q)zs f
d| `.                   / namespace
P| ,`x                  / parameters
L| ,`a                  / locals
G| ``b                  / globals used (b)
D| "{a:6; x+a*b}"       / the source
```

- Inside a suspended function, `zs .z.s` shows the current function (`.z.s` = "self").
- Newer kdb+ (3.5+) has better debugging tools: a stack trace on errors, and `.Q.bt[]`.

### 10.3 Scripts

A **script** is a text file (`.q`) of q code, run top to bottom. The global variables it creates stay in the session.

### 10.3.1 Creating and Loading a Script

Save `mktrades` (9.13.1) plus one line that calls it in a file, e.g. `C:\q4m\trades.q`:

```q
mktrades:{[tickers; sz]
  dt:2015.01.01+sz?31;
  ...
  t}
trades:mktrades[`aapl`goog`ibm; 1000000]
```

Then either:

```q
q)\l /q4m/trades.q           / load it from inside q (or: system "l /q4m/trades.q")
q)count trades
1000000
```

```
> q /q4m/trades.q            / or load it at startup from the OS command line
```

### 10.3.2 Blocks (comments and multi-line code)

```q
a:42
b:0
/
this is a block of
comment text
b:42
and b will not be changed
\
a:43 / this line will be executed
\
nothing from here on will be executed
b:44
```

Result: `a` is 43, and `b` is 0.

- A `/` alone on a line **starts** a block comment, and a `\` alone **ends** it (like `/* */`).
- A `\` alone with no open comment **stops the script** there. Everything after it is ignored.

**Multi-line code in a script** (this is why pasting `mktrades` into the console failed):

- The **first** line starts at column 0.
- **Continuation** lines must be **indented** (at least one space), **including** the closing `}`.
- Blank lines and `/` comment lines are allowed anywhere.
- The console reads one line at a time, so there everything must be on one line.

### 10.3.3 Passing Parameters

Command-line arguments are in **`.z.x`**, a list of **strings**, like Python's `sys.argv[1:]` or Java's `String[] args`:

```q
mktrades:{...}                   / as before
size:"I"$.z.x 0                  / the first argument, parsed as an int (7.3)
trades:mktrades[`aapl`goog`ibm; size]
```

```
> q /q4m/trades.q 2000000
q)count trades
2000000
```

- They're always strings, so parse them with `"I"$`, `"F"$`, `` `$ `` etc.
- The arguments are passed at **startup** (`q script.q args`). The book says this doesn't work with `\l`.
- `\l` must be followed by exactly one space and the path. Extra spaces give an error.

## 11. I/O

How q reads and writes files (binary and text), parses CSV and fixed-width data, and talks to other q processes (IPC), browsers (HTTP) and WebSockets.

**Handles are the core idea:**
- A **symbolic handle** names a resource: `` `:data/t `` (a file) or `` `::5042 `` (a port).
- For **one-off** operations, pass the symbolic handle directly (like Python's `Path.read_text()`).
- For **continuing** operations, `hopen` it to get an **open handle**, use it, then `hclose` it (like `f = open(...)` … `f.close()`).

**Naming convention:** functions with **`0`** in the name deal with **text** (`read0`, `0:`). Functions with **`1`** deal with **binary** (`read1`, `1:`).

- **Windows paths:** q always uses `/`. Write `` `:C:/data/t `` or a relative path like `` `:data/t `` (relative to the folder q was started in). The examples below use the book's `/data/...`.

### 11.1 Binary Data

### 11.1.1 File Handles

A file handle is a symbol that starts with `:`. Directory operations need a trailing `/`.

```q
q)hsym `$"/data/file name.csv"        / string → file handle (adds the colon)
`:/data/file name.csv
q)hsym hsym `$"/data/file name.csv"   / idempotent: doesn't add a second colon
`:/data/file name.csv
```

- `hsym` is handy when a path contains spaces, or is built from a string.

### 11.1.2 `hcount` and `hdel`

```q
q)hcount `:/data/solong.txt    / file size in bytes
35
q)hdel `:/data/solong.txt      / delete the file; returns the handle on success
`:/data/solong.txt
```

- **Gotcha:** `hdel` doesn't ask for confirmation, and errors if the file doesn't exist.

### 11.1.3 Serializing and Deserializing q Entities

`set` writes **any** q value to a file in q's binary format. `get` reads it back. It works like Python's `pickle.dump` and `pickle.load`.

```q
q)`:/data/a set 42
`:/data/a
q)`:/data/L set 10 20 30
`:/data/L
q)`:/data/t set ([] c1:`a`b`c; c2:10 20 30)
`:/data/t
q)get `:/data/a
42
q)get `:/data/L
10 20 30
q)get `:/data/t
c1 c2
-----
a  10
b  20
c  30
q)value `:/data/t             / value works the same as get here
c1 c2
-----
a  10
b  20
c  30
q)t
't
q)\l /data/t                  / \l loads the file INTO a variable named after the file
`t
q)t
c1 c2
-----
a  10
b  20
c  30
```

- `set` creates any missing folders, **overwrites** an existing file, and closes the file itself.

### 11.1.4 Binary Data Files

`hopen` a file, then **apply the handle to data to append** to it:

```q
q)`:/data/L set 10 20 30      / the file must be created with set first
`:/data/L
q)h:hopen `:/data/L
q)h[42]                       / append 42
3i                            / returns the handle (an int; yours may differ)
q)h 100 200                   / append a list
3i
q)hclose h                    / ALWAYS close: flushes the data to disk
q)get `:/data/L
10 20 30 42 100 200
```

- An open handle is **just an int** (`h` is `3i`), so `3i[100 200]` and `hclose 3i` work too.
- **Gotcha:** appending to a file that wasn't created with `set` gives a file that `get` can't read:

```q
q)h:hopen `:/data/new
q)h 100 200 300
3i
q)hclose h
q)get `:/data/new
'/data/new                    / error: not a valid serialized file
```

- **Fun gotcha:** applying an int to data means "write to that handle":

```q
q)a:42
q)b:43
q)a b                         / tries to write 43 to file handle 42!
': Bad file descriptor
```

### 11.1.5 Writing and Reading Binary

```q
q)read1 `:/data/L set 10 20 30          / read1 = the raw bytes of any file
0xfe2007000000000000000000000000000a0000000000000014000000000000001e00000000000000
q)`:/data/answer.bin 1: 0x06072a        / 1: = write raw bytes (no q header)
`:/data/answer.bin
q)read1 `:/data/answer.bin
0x06072a
```

- `set` adds q's own header (the `0xfe20...` at the start). `1:` writes **exactly** the bytes you give it.

### 11.1.6 Using Apply Amend

`.[handle; (); op; data]` works on files too. `:` overwrites and `,` appends:

```q
q).[`:/data/raw; (); :; 1001 1002 1003]   / like set
`:/data/raw
q)get `:/data/raw
1001 1002 1003
q).[`:/data/raw; (); ,; 42]               / append, without hopen/hclose
`:/data/raw
q)get `:/data/raw
1001 1002 1003 42
```

### 11.2 Save and Load on Tables

`save` and `load` are shortcuts for global tables. **The file name is the variable name.**

```q
q)t:([] c1:`a`b`c; c2:10 20 30; c3:1.1 2.2 3.3)
q)save `:/data/t              / writes the global t to /data/t
`:/data/t
q)delete t from `.            / (remove t, to prove load works)
`.
q)t
't
q)load `:/data/t              / creates/overwrites the global t
`t
q)t
c1 c2 c3
---------
a  10 1.1
b  20 2.2
c  30 3.3
```

**With a file extension, `save` writes text** in that format (there's no matching `load` for these):

```q
q)save `:data/t.txt     / tab-separated
q)save `:data/t.csv     / comma-separated
q)save `:data/t.xml     / XML
q)save `:data/t.xls     / Excel
```

```
c1,c2,c3                <- data/t.csv
a,10,1.1
b,20,2.2
c,30,3.3
```

### 11.3 Splayed Tables

- **Without** a trailing `/`, `set` writes the table as **one file**.
- **With** a trailing `/`, it writes a **splayed** table: a **folder** with **one file per column**.

```q
q)`:/data/tsplay/ set ([] c1:10 20 30; c2:1.1 2.2 3.3)
`:/data/tsplay/
```

```
/data/tsplay/
    .d      <- hidden file: the column order
    c1      <- one file per column
    c2
```

```q
q)get hsym `$"/data/tsplay/.d"   / string → symbol (`$) → file handle (hsym) → read (get)
`c1`c2
q)get `:/data/tsplay/.d          / the short literal works the same
`c1`c2
q)get `:/data/tsplay/c1          / a single column file
10 20 30
q)get `:/data/tsplay             / the whole table: q uses .d to put the columns together
c1 c2
------
10 1.1
20 2.2
30 3.3
```

- **`.d`** stores the **column names in order**. Files in a folder have no order, and without `.d` q doesn't recognize the folder as a table. The dot makes it hidden on Linux/Mac, like `.gitignore`.
- Use the `` hsym `$"..." `` form when the path is a **string**: it has spaces (a symbol literal stops at a space), or it's built in code, e.g. `` hsym `$"/data/",tname,"/.d" ``.

- **Why:** a query only loads the columns it uses. For a table with 100 columns where you select 3, that's a huge saving. This is a **column store**, like Parquet.
- The table's name comes from the folder, and the column names from the files.

**Restrictions:**
1. Columns must be **simple lists** (one type) or **compound lists** (lists of same-type lists). General (mixed) lists can't be splayed.
2. **Symbol columns must be enumerated** (7.5). Otherwise you get `'type`.

```q
q)`:/data/tok/ set ([] c1:2000.01.01+til 3; c2:1 2 3)                 / ok
`:/data/tok/
q)`:/data/tok/ set ([] c1:1 2 3; c2:(1.1 2.2; enlist 3.3; 4.4 5.5))   / compound: ok
`:/data/tok/
q)`:/data/toops/ set ([] c1:1 2 3; c2:(1;`1;"a"))       / general list: 'type in the book
`:/data/toops/                                         / ...but works in newer kdb+ (4.1)
q)`:/data/toops/ set ([] c1:`a`b`c; c2:10 20 30)        / symbols not enumerated
'type
```

**Enumerating symbols:** by convention there's one `sym` file in the folder **above** the table (the database root).

```q
q)`:/db/tsplay/ set ([] `sym?c1:`a`b`c; c2:10 20 30)   / by hand
`:/db/tsplay/
q)sym
`a`b`c
q)`:/db/sym set sym                                    / save the sym list next to the table
`:/db/sym
q)`:/db/tsplay/ set .Q.en[`:/db; ([] c1:`a`b`c; c2:10 20 30)]   / the usual way: .Q.en does both
`:/db/tsplay/
```

- `.Q.en[root; table]` enumerates every symbol column against `root/sym`, and creates or updates that file.

### 11.4 Text Data

A text file is a **list of strings**, one per line.

### 11.4.1 Reading and Writing Text Files

```q
q)`:/data/solong.txt 0: ("Life"; "The Universe"; "And Everything")   / 0: = write lines
`:/data/solong.txt
q)read0 `:/data/solong.txt                                           / read0 = read lines
"Life"
"The Universe"
"And Everything"
q)"x"$read0 `:/data/solong.txt        / the bytes of each line
0x4c696665
0x54686520556e697665727365
0x416e642045766572797468696e67
q)"c"$read1 `:/data/solong.txt        / the raw file as one string
"Life\nThe Universe\nAnd Everything\n"
```

- `read0` is like Python's `f.read().splitlines()`. `0:` is like `f.writelines(...)` with newlines added.
- **On Windows**, `0:` writes `\r\n` line endings, so `read1` shows `\r\n` too. `read0` handles both.

### 11.4.2 Using `hopen` and `hclose`

For text, write with **`neg[h]`** (a negative handle writes lines). The plain `h` writes binary.

```q
q)h:hopen `:/data/new.txt
q)neg[h] enlist "This"        / one line (must still be a list of strings)
-3i
q)neg[h] ("and"; "that")
-3i
q)hclose h                    / close the POSITIVE h, not neg[h]
q)read0 `:/data/new.txt
"This"
"and"
"that"
q)h:hopen `:/data/new.txt     / opening an existing file → appends
q)neg[h] ("and"; "more")
-3i
q)hclose h
q)read0 `:/data/new.txt
"This"
"and"
"that"
"and"
"more"
```

### 11.4.3 Preparing Text

`delimiter 0: table` turns a table into a list of strings (in memory, not written yet):

```q
q)t:([] c1:`a`b`c; c2:1 2 3)
q)"\t" 0: t
"c1\tc2"
"a\t1"
"b\t2"
"c\t3"
q)"|" 0: t
"c1|c2"
"a|1"
"b|2"
"c|3"
q)csv                         / a built-in constant
","
q)csv 0: t
"c1,c2"
"a,1"
"b,2"
"c,3"
q)`:/data/t.csv 0: csv 0: t   / prepare, then write: the standard way to export CSV
`:/data/t.csv
```

- `0:` has **three** meanings, depending on its left argument:

| Left argument | Right argument | Meaning |
|---|---|---|
| a file handle | a list of strings | write text |
| a delimiter char | a table | prepare text |
| `(types; widths or delimiter)` | a file or strings | parse text (11.5) |

### 11.5 Parsing Records

`0:` (text) and `1:` (binary) can **parse** records into typed columns. It's q's `pandas.read_csv`. The type letters are the usual cast letters:

| Text | Binary | Type | | Text | Binary | Type |
|---|---|---|---|---|---|---|
| `B` | `b` | boolean | | `S` | `s` | symbol |
| `X` | `x` | byte | | `P` | `p` | timestamp |
| `H` | `h` | short | | `M` | `m` | month |
| `I` | `i` | int | | `D` | `d` | date |
| `J` | `j` | long | | `Z` | `z` | datetime |
| `E` | `e` | real | | `N` | `n` | timespan |
| `F` | `f` | float | | `U` | `u` | minute |
| `C` | `c` | char | | `V` | `v` | second |
| `*` | | string | | `T` | `t` | time |
| space | | **skip** this field | | | | |

### 11.5.1 Fixed-Width Records

`(types; widths) 0: file`. The widths must add up to the record width.

```
1001  98.000ABCDEF1234Garbage2015.01.01      <- /data/Fixed.txt
1002  42.001GHUJKL0123Garbage2015.01.02
1003  44.123nopqrs9876Garbage2015.01.03
```

```q
q)("JFS D";4 8 10 7 10) 0: `:/data/Fixed.txt   / the space in "JFS D" skips "Garbage"
1001       1002       1003
98         42.001     44.123
ABCDEF1234 GHUJKL0123 nopqrs9876
2015.01.01 2015.01.02 2015.01.03
q)flip `c1`c2`c3`c4!("JFS D";4 8 10 7 10) 0: `:/data/Fixed.txt   / columns → table
c1   c2     c3         c4
---------------------------------
1001 98     ABCDEF1234 2015.01.01
1002 42.001 GHUJKL0123 2015.01.02
1003 44.123 nopqrs9876 2015.01.03
q)fixed:read0 `:/data/Fixed.txt
q)("JFS D";4 8 10 7 10) 0: fixed               / also works on strings already in memory
1001       1002       1003
98         42.001     44.123
ABCDEF1234 GHUJKL0123 nopqrs9876
2015.01.01 2015.01.02 2015.01.03
q)("JFS D";4 8 10 7 10) 0: (`:/data/Fixed.txt; 40; 80)   / (file; byte offset; byte count)
1002       1003                                         / → only records 2 and 3
42.001     44.123
GHUJKL0123 nopqrs9876
2015.01.02 2015.01.03
```

- The result is a **list of columns**. `flip` with column names turns it into a table.
- The `(file; offset; length)` form reads part of a huge file. It must start and end exactly on record boundaries. Each record here is 39 chars + `\n` = 40 bytes. **On Windows** with `\r\n` endings it's 41 bytes, so the offsets change.

### 11.5.2 Variable-Length Records

`(types; delimiter) 0: …`

```
1001,DBT12345678,98.6       <- /data/Simple.csv (no header)
1002,EQT98765432,24.75
1004,CCR00000001,121.23
```

```q
q)("JSF"; ",") 0: read0 `:/data/Simple.csv
1001        1002        1004
DBT12345678 EQT98765432 CCR00000001
98.6        24.75       121.23
q)flip `c1`c2`c3!("JSF"; ",") 0: read0 `:/data/Simple.csv
c1   c2          c3
-----------------------
1001 DBT12345678 98.6
1002 EQT98765432 24.75
1004 CCR00000001 121.23
q)("J*F"; ",") 0: read0 `:/data/Simple.csv     / * = keep as a string, not a symbol
1001          1002          1004
"DBT12345678" "EQT98765432" "CCR00000001"
98.6          24.75         121.23
```

**With a header row**, `enlist` the delimiter and you get a **table** straight away:

```
id,ticker,price             <- /data/Titles.csv
1001,DBT12345678,98.6
1002,EQT98765432,24.7
1004,CCR00000001,121.23
```

```q
q)("JSF"; enlist ",") 0: `:/data/Titles.csv
id   ticker      price
-----------------------
1001 DBT12345678 98.6
1002 EQT98765432 24.7
1004 CCR00000001 121.23
```

- **This is the line you'll use most:** `("types"; enlist ",") 0: `:file.csv` = `pd.read_csv("file.csv")`.
- `","` gives a list of columns, `enlist ","` gives a table with the header as column names.

### 11.5.3 Key-Value Records

A three-char format: key type (`S` symbol or `I` int), the key-value separator, then the pair separator.

```q
q)"S=;" 0: "one=1;two=2;three=3"
one  two  three
,"1" ,"2" ,"3"                / keys, values (values stay strings)
q)"S:/" 0: "one:1/two:2/three:3"
one  two  three
,"1" ,"2" ,"3"
q)"I=;" 0: "1=one;2=two;3=three"
1     2     3
"one" "two" "three"
q)flip `k`v!"I=;" 0: "1=one;2=two;3=three"
k v
---------
1 "one"
2 "two"
3 "three"
```

- Useful for parsing FIX messages and similar key=value text.

### 11.6 Interprocess Communication

One q process can talk to another over TCP. Start a **server** that listens on a port, and a **client**:

```
>q -p 5042          / server (or \p 5042 inside a running q)
>q                  / client
```

### 11.6.1 Communication Handle

Form: `` `:host:port ``. An empty host means this machine.

```q
q)`::5042                     / localhost
`::5042
q)`:localhost:5042
q)`:aerowing:5042             / machine name
q)`:198.162.0.2:5042          / IP address
q)`:www.myurl.com:5042        / URL
```

### 11.6.2 Opening a Connection Handle

```q
q)h:hopen `::5042             / client: connect → h is an int
q)h "a:6*7"                   / send a string → the SERVER evaluates it
q)h "a"
42
q)hclose h
```

```q
q)a                           / on the server: a was set there
42
```

- Positive `h` = **synchronous** (wait for the answer). `neg[h]` = **asynchronous** (fire and forget).
- **`neg[h]` means different things depending on the handle:**

| Handle from | `h data` | `neg[h] data` |
|---|---|---|
| a file: `` hopen `:f `` (11.4.2) | write **binary** | write **text lines** |
| a connection: `` hopen `::5042 `` | **sync** call (waits, returns the result) | **async** call (doesn't wait, returns nothing) |

- Either way, close with `hclose h` (the positive one).

### 11.6.3 Remote Execution

**Sending a function plus its arguments** as a list `(f; arg1; arg2; …)`:

```q
q)h:hopen `::5042             / client
q)h ({x*y}; 6; 7)             / the function itself is sent and runs on the server
42
q)f:{x*y}
q)h (f; 6; 7)
42
```

**Better: define the function on the server and call it by name** (a symbol):

```q
q)g:{x*y}                     / server
```

```q
q)h (`g; 6; 7)                / client
42
```

**Remote "stored procedure":**

```q
q)t:([] c1:`a`b`c; c2:1 2 3)                   / server
q)f:{[x] select c2 from t where c1=x}
```

```q
q)h (`f; `b)                                   / client
c2
--
2
```

- **Security gotcha:** by default a server **evaluates anything** it receives, including `h "exit 0"` or `h "hdel ..."`. Strings and sent functions are like SQL injection waiting to happen. In production, only accept `` (`name; args) `` calls to approved functions (see `.z.pg` below).

### 11.6.4 Synchronous and Asynchronous Messages

| | Sync `h msg` | Async `neg[h] msg` |
|---|---|---|
| client waits? | yes, blocks until the result | no, continues at once |
| returns | the result | nothing |
| order | in order | **not guaranteed** |
| like | a normal function call / HTTP request | putting a message on a queue |

```q
q)sq:{0N!x*x}                 / server (0N! prints on the server console)
```

```q
q)neg[h] (`sq; 5)             / client: no result comes back
q)
```

```
25                            / ...printed on the server console
```

```q
q){neg[h] (`sq; 5); 42}[]     / the client doesn't wait: it returns 42 at once
42
```

- **Gotcha:** async messages are buffered. Before `hclose`, send an empty sync "chaser", `h ""`, so the buffer is flushed.

### 11.6.5 Processing Messages

**Callbacks:** while the server handles a message, **`.z.w`** is the handle back to the caller:

```q
q)f:{show "Received ",string x; neg[.z.w] (`mycallback; x+1)}    / server
```

```q
q)mycallback:{show "Returned ",string x;}                        / client
q)neg[h] (`f; 42)
q)"Returned 43"                                                  / the server called us back
```

- **Always call back async (`neg[.z.w]`).** A sync call back while the client is waiting on the server = **deadlock**.

**Message handlers**: override these on the server to control what happens:

| Handler | Runs when |
|---|---|
| `.z.pg` | a **sync** message arrives (p = port, g = get) |
| `.z.ps` | an **async** message arrives (s = set) |
| `.z.po` | a connection **opens** (argument = handle) |
| `.z.pc` | a connection **closes** (argument = handle) |

```q
q).z.ps:{show "ignore"}       / server: ignore all async messages
```

```q
q)neg[h] "6*7"                / client → the server prints "ignore"
```

**A safer sync handler**: only allow `` (`name; args) `` calls, with protected evaluation (10.1.8):

```q
q).z.pg:{$[-11h=type first x; .[value first x; 1_x; ::]; `unsupported]}   / server
```

```q
q)h (`sq; 5)                  / client: call by name → allowed
25
q)h (`sq; `5)                 / error inside sq → caught, error text returned
"type"
q)h "6*7"                     / a string → refused
`unsupported
q)h ({x*y};6;7)               / a sent function → refused
`unsupported
```

- `-11h=type first x` checks "is the first item a symbol?" `value` turns the name into the function. `.[f; args; ::]` = try/catch that returns the error string.

**Tracking connections** with `.z.po` and `.z.pc`:

```q
q)Registry:([zw:`int$()] callback:`symbol$())          / server
q)register:{[cb] `Registry upsert (.z.w; cb);}
q).z.po:{`Registry upsert (x; `unregistered);}
q).z.pc:{delete from `Registry where zw=x;}
```

```q
q)h:hopen `::5042                                      / client connects
```

```q
q)Registry                                             / server
zw| callback
--| ------------
6 | unregistered
```

```q
q)neg[h] (`register; `mycallback)                      / client registers
```

```q
q)Registry                                             / server
zw| callback
--| ----------
6 | mycallback
```

```q
q)hclose h                                             / client disconnects → .z.pc removes the row
```

### 11.6.6 Remote Queries

A realistic setup: save a big table to disk, serve it, and query it from a client.

```q
q)trade:mktrades[`aapl`goog`ibm; 1000000]      / mktrades from 9.3.1
q)(`:/db/trade/) set .Q.en[`:/db;] trade       / splay it with enumerated symbols
`:/db/trade/
```

```q
q)\p 5042                                      / server
q)\l /db                                       / load the database
q)select from trade where dt=2015.01.01,sym=`ibm
dt         tm           sym qty  px
---------------------------------------
2015.01.01 00:00:01.796 ibm 7080 218.74
2015.01.01 00:00:10.581 ibm 3250 206.88
..
```

```q
q)h:hopen `::5042                              / client: sending a query string works...
q)h "select from trade where dt=2015.01.01,sym=`ibm"     / ...but it's bad practice (injection)
dt         tm           sym qty  px
---------------------------------------
2015.01.01 00:00:01.796 ibm 7080 218.74
..
```

**Better**: a stored procedure on the server, written as a functional select (9.12):

```q
q)extract:{[tn;cnms;dtrng] ?[tn;enlist (within;`dt;dtrng);0b;cnms!cnms]}    / server
```

```q
q)h (`extract;`trade;`dt`tm`sym`qty`px;2015.01.01 2015.01.02)           / client
dt         tm           sym  qty  px
----------------------------------------
2015.01.01 00:00:01.194 aapl 6770 94.62
2015.01.01 00:00:01.796 ibm  7080 218.74
..
```

- A real production version would also validate inputs, use protected evaluation and check permissions.

### 11.7 HTTP and WebSockets

### 11.7.1 HTTP Connections

**A q port is also a web server.** With a server on 5042, browse to:

```
http://localhost:5042/?6%2A7          → shows 42   (%2A is *)
```

- `.z.ph` handles HTTP **GET** (the default evaluates the query text). `.z.pp` handles **POST** (no default).

```q
q).z.ph:{show x 0; show x 1; string value 1_x 0}    / server: show the request, return the result
```

```
http://localhost:5042/?6*7            → the page shows "42"
```

```q
q)"?6*7"                              / x 0 = the query text
Host            | "localhost:5042"    / x 1 = the HTTP headers (a dictionary)
Connection      | "keep-alive"
User-Agent      | "Mozilla/5.0 ..."
..
```

### 11.7.2 Basic WebSockets

- A **WebSocket** starts as an HTTP request and is then "upgraded" to a permanent two-way connection. Either side can send at any time.
- q only supports **async** messages over WebSockets.
- The browser uses KX's `c.js` for `serialize` and `deserialize` (q's binary format in JavaScript).

Browser side (the key parts of `sample1.html`):

```javascript
var serverurl = "//localhost:5042/", c = connect(), ws;
function connect() {
    ws = new WebSocket("ws:" + serverurl);
    ws.binaryType = "arraybuffer";
    ws.onopen = function(e) {                       // on connect: send a question
        ws.send(serialize({ payload: "What is the meaning of life?" }));
    };
    ws.onmessage = function(e) {                    // on reply: show it on the page
        sayN(deserialize(e.data));
    };
}
function sayN(n) { document.getElementById('answer').textContent = n; }
```

q side:

```q
q)\p 5042
q).z.ws:{0N!-9!x; neg[.z.w] -8!42}    / .z.ws = WebSocket message handler
```

- `-9!x` **deserializes** the bytes from the browser (q prints the request dictionary).
- `-8!42` **serializes** 42 to bytes. `neg[.z.w]` sends it back async, and the page shows **42**.

### 11.7.3 Pushing Data to the Browser

Once connected, the **server can push** without being asked, e.g. live prices:

```q
q)\p 4242
q)answer:42
q).z.po:{`requestor set x; system "t 1000";}       / on connect: remember the handle, start a 1-second timer
q).z.ts:{neg[requestor] -8!answer; answer+:1;}     / every tick: push answer, then add 1
```

- `\t 1000` starts a timer, and **`.z.ts`** runs on every tick (like `setInterval` in JavaScript). The browser page shows 42, 43, 44… once a second.
- The browser side is the same as above, with an empty `onopen` (it doesn't need to ask).
- **Newer kdb+ (3.3+):** `.z.wo` and `.z.wc` run when a **WebSocket** opens or closes. `.z.po` and `.z.pc` fire for **every** connection on the port.

### Chapter 11 summary

| You want | q |
|---|---|
| to save or load any value | `` `:f set x `` / `` get `:f `` |
| to append to a binary file | `h:hopen `:f; h data; hclose h` |
| to write or read text lines | `` `:f 0: strings `` / `` read0 `:f `` |
| to append text lines | `neg[h] strings` |
| to export CSV | `` `:f.csv 0: csv 0: t `` (or `` save `:t.csv ``) |
| to read a CSV with a header | `` ("JSF"; enlist ",") 0: `:f.csv `` |
| to read fixed-width data | `` ("JFS D"; 4 8 10 7 10) 0: `:f `` |
| to splay a table | `` `:db/t/ set .Q.en[`:db; t] `` |
| to connect to a server | `` h:hopen `::5042 `` |
| sync / async calls | `` h (`f; args) `` / `` neg[h] (`f; args) `` |
| the caller's handle | `.z.w` |
| handlers | `.z.pg` (sync), `.z.ps` (async), `.z.po` / `.z.pc` (open / close), `.z.ph` (HTTP), `.z.ws` (WebSocket), `.z.ts` (timer) |

## 12. Workspace Organization

How to organize global names with **namespaces** (called **contexts** in q), so that scripts don't overwrite each other's globals.

### 12.0 Overview

- The **workspace** is everything you've created in the session: variables, functions, tables, open handles and so on.
- Locals are safe inside their function. **Globals are not**: if two scripts both define `counter`, the second one silently overwrites the first.
- The fix is **namespaces**, like Java packages or Python modules.

### 12.1 Namespaces

q uses `.` as the separator. A namespace is called a **context**.

| | Java | Python | q |
|---|---|---|---|
| a namespace | `package com.jab` | module `jab` | context `.jab` |
| a qualified name | `com.jab.Util.x` | `jab.util.x` | `.jab.util.x` |

- `.jab.x` is the variable `x` in context `.jab`.
- **The root is different from a filesystem:** `.foo` means the **context** `foo`, **not** a root variable `foo`. A root variable `x` is just written `x`.
- **Fact of life #1:** inside a function you can't tell from the syntax whether `x` is a local or a root global.
- **Gotcha:** assigning to `.foo` replaces the **whole** `foo` context, not one variable.

### 12.2 Contexts

- A context **is just a dictionary**: names map to values.
- Context names follow the usual name rules, plus `.`: `.a`, `.cat`, `.an_ugly_context_name`. Contexts can nest: `.cat.bengal.nuba`.
- **Fact of life #2:** whether `.a.b` is a context or a variable depends on its **value**. A dictionary in the right format is a context; anything else is a variable.
- **Reserved by KX:** all single-letter contexts (`.q .Q .h .j .o .u .z` …) and `.kx`. Don't put your own code there, and don't override KX functions.

### 12.3 Creating Contexts

There's no `mkdir` step: using a qualified name creates the context.

```q
q)answer:42                    / a root global (try to avoid these)
q)calculate:{(x*x)+(-1*x)+1}
q).foo.a:42                    / creates the foo context
q).foo.double:{2*x}            / adds to the existing foo
q).bar.a:43                    / creates bar
q).bar.double:{2*x}            / a different double: no clash with .foo.double
q)key `                        / list the contexts under root
`q`Q`h`j`o`foo`bar
q).apl.core.calc.array.fill0:{0.0^x}   / creates every level in one go
```

### 12.4 Context as Dictionary

```q
q).Q.s1 get `.                 / root in a fresh session = an empty dictionary
"(`symbol$())!()"
q).jab.wrong:43
q)get `.jab                    / the dictionary behind .jab
     | ::                      / a placeholder so the values stay a general list (any type allowed)
wrong| 43
q)a:42
q)`.[`a]                       / look up a in the root dictionary
42
q)`.jab[`wrong]
43
q){a:43; `.[`a]}[]             / reaches the global a, even though the local a hides it
42                             / the book calls this a trick: don't use it
q){`a set 1+ get `a}[]         / the right way to read and write a global inside a function
`a
q)a
43
```

- Entries are kept **sorted by name**.
- `.jab` is a **separate** dictionary, not stored inside the root dictionary.
- **Advice:** inside functions, use `` get `name `` and `` `name set value `` to work with globals.

### 12.5 Expunging from a Context

```q
q)a:42
q).jab.wrong:43
q)delete a from `.             / remove a from the root (like Python's del)
`.
q)a
'a                             / gone
q)delete wrong from `.jab      / remove from a context
`.jab
q)\v                           / list the variables in the current context
`symbol$()
q)\v .jab
`symbol$()
```

- Don't edit the dictionary by hand: use ``delete … from `ctx``.

### 12.6 Saving and Loading Contexts

A context is a dictionary, so it can be saved like any other value (11.1.3):

```q
q)`:/data/root set get `.      / save the whole root to a file
`:/data/root
q)`. set get `:/data/root      / load it back: REPLACES everything in root
```

- This gives you an easy checkpoint of your app's state, if your globals are well organized. Like pickling `globals()`.

### 12.7 Working in a Context

`\d` is like `cd` for contexts. The prompt shows where you are:

```q
q).jab.util.counter:0
q).jab.util.incrctr:{[] `.jab.util.counter set 1+get `.jab.util.counter}
q).jab.util.incrctr[]
`.jab.util.counter
q)\d .jab                      / "cd" into .jab
q.jab)util.incrctr[]           / relative names now work
`.jab.util.counter
q.jab)util.counter
2
q.jab)\d .                     / back to root
q)
```

**The tricky part:** a function binds its unqualified globals to the context that was current **when it was defined**, and that isn't visible in the code.

```q
q)state:`NY
q).jab.f1:{[] state}           / defined from root → uses the root state
q)\d .jab
q.jab)state:0N                 / this is .jab.state
q.jab)f2:{[] state}            / defined inside .jab → uses .jab.state
q.jab)\d .
q).jab.f1[]
`NY
q).jab.f2[]
0N
q).jab.f1
{[] state}                     / the bodies look IDENTICAL,
q).jab.f2
{[] state}                     / but they read different variables!
```

- **Fact of life #3:** that binding isn't displayed, so you have to know how a function was defined.
- **Fact of life #4:** `\d` only goes **one level** below root:

```q
q)\d .jab.util
'.jab.util                     / error (still true in kdb+ 4.1)
```

**The book's advice: avoid `\d`. Always use fully qualified names.**

```q
q).jab.geog.state:`NY
q).jab.geog.f1:{[] .jab.geog.state}        / no doubt about which state
q).jab.machine.state:0N
q).jab.machine.f2:{[] .jab.machine.state}
q).jab.geog.f1
{[] .jab.geog.state}
q).jab.machine.f2
{[] .jab.machine.state}
```

Rules of thumb:
- Group related functions and their data in one context with a descriptive name, at any depth.
- Use lowercase context names.
- Define everything from root, with full names.
- Refer to everything with full names.

### Chapter 12 summary

| You want | q |
|---|---|
| to create a context | just assign: `.ctx.x:1` |
| to list contexts | `` key ` `` |
| to see a context's contents | `` get `.ctx `` |
| to read or write a global by name | `` get `x `` / `` `x set v `` |
| to remove a name | `` delete x from `.ctx `` |
| to list variables | `\v` / `\v .ctx` |
| to save or restore a context | `` `:f set get `.ctx `` / `` `.ctx set get `:f `` |
| to change the current context | `\d .ctx` (one level only, so avoid it) |

## 13. Commands and System Variables

The "control panel" of a q session. It has three parts:

| Part | Looks like | Like |
|---|---|---|
| **commands** (13.1) | `\p 5042`, `\t`, `\l file.q` | shell or IPython magic commands (`%timeit`, `%cd`) |
| **command-line parameters** (13.2) | `q script.q -p 5042 -s 4` | `java -Xmx4g ...` / `python -X ...` startup flags |
| **system variables** (13.3) | `.z.p`, `.z.pg`, `.z.ts` | `System.currentTimeMillis()`, `os.getpid()`, plus event-handler hooks |

### 13.1 Command Format

- A **backslash**, then the command name, then **one space** and an optional parameter: `\p 5042`.
- Names are **case-sensitive**: `\p` (port) and `\P` (precision) are different commands.
- **With no parameter, a command shows the current value.** With one, it sets it: `\p` shows the port, `\p 5042` sets it.
- **In code, use `system`** with the command as a string, **without** the backslash:

```q
q)system "p 5042"          / same as \p 5042, but usable inside functions and scripts
q)system "p"               / read a value back into a variable
5042i
```

- You *could* use `value "\\p 5042"`, but the book says never to do that in production. `system` checks the command for you, and there's no escaped backslash to get wrong.

### 13.1.1 List Tables `\a`

```q
q)\a                       / tables in the current context
`symbol$()
q)t:([] c1:`a`b`c; c2:10 20 30)
q)\a
,`t
q).jab.t:([] c1:`a`b`c; c2:10 20 30)
q)\a .jab                  / tables in another context
,`t
```

### 13.1.2 Views `\b`

```q
q)\b
`symbol$()
q)a:42
q)b::a+1                   / views (9.11)
q)c::b*b
q)\b                       / list the views
`s#`b`c
```

- **Gotcha:** define each view **on its own line**. In a script, `a:42; b::a+1` on one line does **not** make `b` a view. Inside a multi-statement line, `::` is just a global assignment.

### 13.1.3 Pending Views `\B`

A view is **lazy**: it's only recalculated when you use it. `\B` lists views that are out of date.

```q
q)x:42
q)a::x+1
q)\B                       / a hasn't been calculated yet
,`a
q)a                        / using it → it is calculated
43
q)\B                       / now up to date
`symbol$()
```

### 13.1.4 Console Size `\c`

```q
q)\c                       / rows and columns (default 25 80)
25 80i
q)\c 10 20                 / tiny console
q)2#enlist "abcdefghijkmlnopqrstuvwxyz"
"abcdefghijkmlnop.."       / cut at 20 columns → the ".." you've seen before
"abcdefghijkmlnop.."
```

- This is the fix for the `..` truncation: `\c 50 200`. To make it permanent, put it in `q.q` in your QHOME folder, which q loads at startup.

### 13.1.5 Web Console Size `\C`

The same as `\c`, but for results shown in a **browser** (11.7.1). Open a port, browse to `http://localhost:5042/?10 cut til 20`, then `\C 10 20` and refresh. The rows are cut off with `..`.

### 13.1.6 Change OS Directory `\cd`

```q
q)\cd                      / show the current folder (like pwd)
"/Users/jeffry"
q)\cd /data/new            / change folder (created if it doesn't exist)
```

- On Windows: `\cd C:/q`, and `\dir` instead of `\ls`.

### 13.1.7 Context `\d`

```q
q)\d                       / current context
`.
q)\d .jab                  / switch (created if needed)
q.jab)\d
`.jab
q.jab)\d .                 / back to root
q)
```

- See 12.7. The book's advice: **avoid `\d`** and use full names.

### 13.1.8 Error Trap `\e`

- `\e 0` (the default): if a **client's** request (IPC) errors on the server, the error goes back to the client and the server carries on. **This is what you want in production.**
- `\e 1`: the server **stops at the error** (`q))` prompt, 10.2) so you can debug it. Use it only in development.

### 13.1.9 Functions `\f`

```q
q)\f
`symbol$()
q)f:{x*x}
q)g:{x*x*x}
q)\f                       / function names in this context
`s#`f`g
q).jab.f:{[] 42}
q)\f .jab
,`f
```

### 13.1.10 Garbage Collection `\g`

How q handles memory (from KX's CTO):

- q uses **reference counting**: an object is freed as soon as nothing refers to it. There's no Java/Python-style GC pause.
- Freed memory usually goes back to **q's own heap** (for reuse), not to the operating system.
- `\g 1`: big blocks (64 MB or more) go straight back to the OS. `\g 0` (default): keep them.
- **`.Q.gc[]`** = "tidy the heap and give unused big blocks back to the OS". Call it after deleting a huge table if you want the memory to show as free.
- If q can't get more memory, it runs `.Q.gc[]` and tries again. If that fails it **exits with `'wsfull`** (workspace full).

### 13.1.11 Load `\l`

`\l` loads a **file** or a **folder**:

| `\l` target | What happens |
|---|---|
| a script `x.q` | runs it line by line (10.3) |
| a serialized file (e.g. `sym`) | loads it into a variable named after the file (11.1.3) |
| a splayed table folder | maps it as a table named after the folder (11.3) |
| a database root folder | loads every table in it, then runs any scripts |

```q
q)\l /mypath/sp.q          / run a script
q)\l /mypath/db            / load a database
q)\l .                     / reload the current database (after new data was written)
```

- **Gotcha:** loading a database folder **changes the OS working directory** to that folder.

### 13.1.12 GMT Offset `\o`

q has **two clocks**: **lowercase = GMT/UTC**, **UPPERCASE = local time**.

```q
q).z.t                     / GMT time
15:20:10.892
q).z.T                     / local time (New York)
11:20:07.700
q)\o                       / offset: null = use the operating system's time zone
0Ni
q).z.t-.z.T
04:00:00.000
q)\o -10                   / pretend we're in Hawaii (UTC-10)
q).z.T
05:21:23.155
q).z.t-.z.T
10:00:00.000
```

- An offset below 24 is **hours**, 24 or more is **minutes** (for zones like India's +5:30, use `\o 330`).

### 13.1.13 Port `\p`

```q
q)\p                       / 0 = no port open: no one can connect
0i
q)\p 5042                  / open port 5042: now this q is a server (11.6)
q)\p
5042i
q)\p 0                     / close the port
```

- **Security:** an open port accepts **anyone** on the network, including web browsers, and by default runs whatever they send. In production, add user checks (`-u`, `.z.pw`) and a safe `.z.pg` (11.6.5).

### 13.1.14 Display Precision `\P`

```q
q)\P                       / digits shown (default 7)
7i
q)1%3
0.3333333
q)\P 0                     / 0 = show everything
q)1%3
0.33333333333333331        / the real stored double (17 digits, rounding error visible)
q)2%3
0.66666666666666663
```

- **Only the display changes**, never the stored value. It's like `pd.set_option("display.precision", ...)`.
- To format a number as a string with fixed decimals, use `.Q.f` or `.Q.fmt`: `.Q.f[2;3.14159]` → `"3.14"`.

### 13.1.15 Replication `\r`

Reserved for replicating servers. Don't use it by hand.

### 13.1.16 Slaves `\s`

Read-only: how many worker threads q was started with (`-s`, 13.2.13). They're used by `peach` (parallel each). Newer docs call them **secondary threads**.

### 13.1.17 Random Seed `\S`

```q
q)\S                       / the seed (default -314159)
-314159i
q)5?10
8 1 9 5 4
q)5?10
6 6 1 8 5
q)\S -314159               / reset the seed...
q)5?10
8 1 9 5 4                  / ...same "random" numbers again
```

- Like `random.seed(...)` in Python or `new Random(seed)` in Java.
- **Every fresh q session starts with the same seed**, so `5?10` gives `8 1 9 5 4` every time you start q. For different numbers each run, use `\S` with something that changes, e.g. `system "S ",string `int$.z.t`.

### 13.1.18 Timer `\t`

**Run a function every N milliseconds**, like `setInterval` in JavaScript or a Java `ScheduledExecutorService`:

```q
q).z.ts:{show .z.P}        / 1. define what to do on each tick
q)\t 2000                  / 2. start: tick every 2000 ms
q)2015.03.24D10:59:34.993826000
2015.03.24D10:59:36.993888000
2015.03.24D10:59:38.992911000
\t 0                       / 3. stop (type it even while output is scrolling)
q)
```

- `.z.ts` is the handler and `\t N` is the interval. You need both.
- The ticks aren't exact to the millisecond. They depend on the OS clock.
- Real uses: publish data every second, flush a buffer, a heartbeat check. See 11.7.3.

### 13.1.19 Elapsed Time `\t expr`

**The same `\t`, followed by an expression, means "time this":**

```q
q)\t sum til 100000        / milliseconds
0                          / too fast to measure once...
q)\t:1000 sum til 100000   / ...so run it 1000 times
453
```

- Like `%timeit` in IPython or `System.nanoTime()` before and after in Java.
- **Don't mix them up:** `\t 2000` (a number) **sets the timer**. `\t expr` (code) **times the code**.

### 13.1.20 Time and Space `\ts expr`

```q
q)\ts log til 100000       / milliseconds, bytes of memory used
4 3145856
q)\ts:100 log til 100000   / 100 times
248 3145824
```

- 3145856 bytes ≈ 3 MB: the 100,000 floats (800 KB), plus q's working memory, rounded up to its block size.
- Use it to compare two ways of writing a query: faster **and** smaller.

### 13.1.21 Timeout `\T`

`\T 10` stops any **client** request that runs longer than 10 seconds (`'stop`). It protects a server from someone's runaway query. The default is 0 (no limit).

### 13.1.22 Reload Passwords `\u`

Reloads the user/password file given with `-u` (13.2.17) without restarting q.

### 13.1.23 Variables `\v`

```q
q)\v
`symbol$()
q)a:b:c:42
q)\v                       / variables in the current context
`a`b`c
q).jab.a:43
q)\v .jab
,`a
```

- `\a` lists tables, `\f` functions and `\v` variables. It's like `dir()` or `globals()` in Python.

### 13.1.24 Workspace `\w`

**Memory usage**, like Java's `Runtime.totalMemory()`. Returns 6 numbers, all in bytes:

```q
q)\w
118256 67108864 67108864 0 0 17179869184
q)bigdata:til 200000000    / 200 million longs = 1.6 GB
q)\w
2147601952 2214592512 2214592512 0 0 17179869184
```

| # | Meaning | Before → after |
|---|---|---|
| 1 | **in use** now | 118 KB → 2.1 GB |
| 2 | **heap** (memory q has taken from the OS) | 64 MB → 2.2 GB |
| 3 | the most heap used so far (peak) | |
| 4 | the limit set with `-w` (0 = none) | |
| 5 | mapped files (splayed tables from disk) | |
| 6 | the machine's **physical RAM** | 16 GB |

```q
q)\w 0                     / symbols: how many, and the bytes they use
566 18470
```

- Symbols are **never freed** (they're interned, like Java's string pool). Creating millions of unique symbols, e.g. `1000000?`5`, permanently uses memory. That's why 11.5.2 says to use strings (`*`) for unique text.

### 13.1.25 Week Offset `\W`

Which day **starts a week**, for casting to `` `week ``. 0 = Saturday, 1 = Sunday, **2 = Monday (default)**.

```q
q)\W
2i
q)group `week$2015.01.01+til 10          / 10 days from Thu 1 Jan 2015
2014.12.29| 0 1 2 3                      / week starting Monday 29 Dec: days 0-3 (Thu-Sun)
2015.01.05| 4 5 6 7 8 9                  / week starting Monday 5 Jan
q)\W 0                                   / weeks start on Saturday
q)group `week$2015.01.01+til 10
2014.12.27| 0 1                          / Sat 27 Dec: Thu, Fri
2015.01.03| 2 3 4 5 6 7 8                / Sat 3 Jan
2015.01.10| ,9
q)\W 1                                   / weeks start on Sunday
q)group `week$2015.01.01+til 10
2014.12.28| 0 1 2
2015.01.04| 3 4 5 6 7 8 9
```

- `` `week$date `` returns the **first day of that date's week**. `group` collects the indexes of the days in each week.

### 13.1.26 Restore a Handler `\x`

Undo your own `.z.*` handler and go back to q's default:

```q
q).z.pi:{"==>",.Q.s value x}     / .z.pi = "what happens when I type at the console"
q)42
==>42                            / every result now gets a prefix
q)43
==>43
q)\x .z.pi                       / remove it
==>q)43
43                               / back to normal
```

- It doesn't work for `.z.ph`, because that has no default to go back to.

### 13.1.27 Date Format `\z`

How `"D"$` reads **slash dates**: month first (US, the default) or day first (UK/Europe):

```q
q)\z                             / 0 = mm/dd/yyyy
0i
q)"D"$"12/31/2015"
2015.12.31
q)"D"$"31/12/2015"
0Nd                              / there's no month 31 → null, NOT an error
q)\z 1                           / 1 = dd/mm/yyyy
q)"D"$"12/31/2015"
0Nd
q)"D"$"31/12/2015"
2015.12.31
```

- **Gotcha:** a wrong format gives a **silent null**, not an error, so check for nulls after parsing a CSV. The `yyyy.mm.dd` and `yyyy-mm-dd` forms always work, whatever `\z` is set to.

### 13.1.28 Lock a Script `\_`

**Ship code without showing the source**, a bit like distributing only `.class` files instead of `.java`:

```q
q)\_ sensitive.q                 / creates sensitive.q_ (scrambled)
`sensitive.q_
q)\l sensitive.q_                / load the locked version
q)secret
42
q)reveal[]                       / the functions work...
42
q)reveal                         / ...but the source is hidden
locked
```

- `\_` with no argument shows whether the session was started with `-b` (13.2.1).

### 13.1.29 Redirect Output `\1` and `\2`

Send stdout (`\1`) or stderr (`\2`) to a file, like `> out.txt` and `2> err.txt` in a shell:

```q
q)\1 /data/out.txt
q)1+2*til 5                      / the result goes to out.txt, not the screen
q)\2 /data/err.txt
q)6*`7                           / the error goes to err.txt
```

```
out.txt:  1 3 5 7 9
err.txt:  q)'type
```

### 13.1.30 Operating System Commands

**Anything that isn't a q command goes to the OS shell**, and the output comes back as a list of strings:

```q
q)\pwd                           / Linux/Mac (on Windows: \cd or \dir)
"/q4m"
q)\ls /pages
"c.js"
"sample0.html"
..
q)pages:system "ls /pages"       / the same, in code → a list of strings
```

- On Windows: `system "dir"`, `system "echo %USERNAME%"`.
- **Gotcha:** if the OS command fails, q raises `'os`. In code, wrap it in protected evaluation (10.1.8): `@[system; "dir nothere"; {"failed: ",x}]`.

### 13.1.31 Interrupt: Ctrl-C and Ctrl-Z

- **Ctrl-C** stops a long-running calculation (a very tight loop may not notice it right away).
- **Ctrl-Z** **kills the q session**, and everything in memory is lost.

### 13.1.32 Terminate `\`

**A single `\` leaves one level of a suspended function** (the `q))` prompt, 10.2):

```q
q)f:{x*y}
q)f[2;`3]
'type                            / number * symbol → error, f is paused
q))\                             / leave the paused function
q)
```

- **Gotcha:** typing `\` at the **normal** `q)` prompt switches to the **k language** (the language q is built on). The `q)` prompt disappears and many q keywords stop working. Type `\` again to get back to q.

If your prompt ever "disappears", type `\` and press Enter.

### 13.1.33 Exit `\\`

`\\` **ends the q process at once**, with **no "are you sure?"** and no save. In code, use **`exit 0`** (or another exit code, like `System.exit(n)`).

### 13.2 Command Line Parameters

Startup flags:

```
q [file or folder] [-flag value] ...
q trade.q -p 5042 -s 4 -c 50 200
```

- A file or folder name right after `q` is loaded at startup, like `\l`.
- Most flags are the startup version of a `\` command:

| Flag | What it does | Same as |
|---|---|---|
| `-b` | **block** clients from changing anything (read-only server; the console is still allowed) | |
| `-c r c` | console size (default 25 80) | `\c` |
| `-C r c` | web console size (default 36 2000) | `\C` |
| `-e 0/1` | error trapping for client requests | `\e` |
| `-g 0/1` | garbage collection mode | `\g` |
| `-l` / `-L` | **log** client updates to disk (see below) | |
| `-o n` | GMT offset | `\o` |
| `-p n` | open a port | `\p` |
| `-p -n` | open a port in **multithreaded** mode (each client request in its own thread) | |
| `-P n` | display precision | `\P` |
| `-q` | **quiet**: no banner, no prompt (for scripts and services) | |
| `-r` | start a replicating server | |
| `-s n` | n worker threads for `peach` | `\s` |
| `-t ms` | timer interval | `\t` |
| `-T sec` | client request timeout | `\T` |
| `-u 1` | **disable** OS commands (`system`, `\ls`, …) | |
| `-u file` | check client logins against a user:password file; clients can only touch files **under the database folder** | `\u` |
| `-U file` | the same login check, but **no** folder restriction | |
| `-w MB` | memory limit; exceeding it → `'wsfull` and q **exits** | |
| `-W n` | week start day | `\W` |
| `-z 0/1` | date format | `\z` |

### 13.2.6 Logging `-l` (the hard one)

**A simple crash-recovery system**, like a database's write-ahead log:

- Every **update** a client sends is appended to a `.log` file.
- `\l` (with no argument) takes a **checkpoint**: it saves the whole root context to a `.qdb` file and empties the log.
- After a crash, start q the same way. It loads the `.qdb` (the last checkpoint), then **replays** the `.log` (everything since). You're back where you were.

```
>q /data/logdemo -l              / uses /data/logdemo.log and /data/logdemo.qdb
q)0 "a:42"                       / handle 0 = "send to myself", so it's logged
q)0 "b:43"
q)\l                             / checkpoint
q)\\                             / quit (or crash)
>q /data/logdemo -l              / restart → restored
q)a
42
q)b
43
```

- Only **messages** are logged. `a:42` typed directly at the console is not; that's why the demo uses `0 "..."`. Handle **0** is the process itself.
- `-L` is the same as `-l`, but forces each log write to the physical disk (safer, slower).

### 13.3 System Variables `.z.*`

The `.z` context holds two kinds of things:
- **read-only info** (time, host, process ID, version)
- **handler hooks** you can assign functions to (`.z.pg`, `.z.ts`, …)

**Info: time** (lowercase = **GMT/UTC**, UPPERCASE = **local**):

| GMT | Local | Type | Example |
|---|---|---|---|
| `.z.p` | `.z.P` | timestamp (nanoseconds) | `2015.03.26D17:40:21.997067000` |
| `.z.d` | `.z.D` | date | `2015.03.26` |
| `.z.t` | `.z.T` | time (ms) | `17:40:21.997` |
| `.z.n` | `.z.N` | timespan | `0D17:40:21.997067000` |
| `.z.z` | `.z.Z` | datetime (**deprecated**, use `.z.p` / `.z.P`) | |

```q
q).z.P-.z.p                      / your local offset from GMT (here: US Eastern)
-0D05:00:00.000000000
```

- Tip: store timestamps in **GMT** (`.z.p`) and only convert to local for display. Same advice as in Java/Python.

**Info: the environment:**

| Variable | Meaning | Example |
|---|---|---|
| `.z.a` | IP address of the caller (or yourself), as an int | see below |
| `.z.c` | number of CPU cores | `8i` |
| `.z.f` | startup script name | `` `trade.q `` |
| `.z.h` | host name | `` `aerowing.local `` |
| `.z.i` | process ID (like `os.getpid()`) | `4903i` |
| `.z.k` | release date | `2025.12.18` |
| `.z.K` | version | `4.1` |
| `.z.l` | license info | |
| `.z.o` | OS | `` `w64 `` (Windows 64), `` `l64 ``, `` `m64 `` |
| `.z.q` | started with `-q` (quiet)? | `0b` |
| `.z.u` | user name (of the client, while handling a client message) | `` `saeed `` |
| `.z.w` | handle of the caller (0 at the console) | `0i` |
| `.z.W` | open handles and their unsent bytes | |
| `.z.x` | command-line arguments after the script (10.3.3) | `("42";"forty";"2.0")` |
| `.z.X` | the **whole** raw command line | |
| `.z.zd` | default compression settings for files | `17 2 6` |

**`.z.a`: decoding the IP address.** The address is packed into one 32-bit int. Split it into 4 bytes:

```q
q).z.a
-1407972861i
q)0x0 vs .z.a                    / 0x0 vs = "split into bytes"
0xac140a03
q)`int$0x0 vs .z.a               / bytes → numbers
172 20 10 3i                     / = 172.20.10.3
```

**`.z.b`: view dependencies**, i.e. who depends on whom:

```q
q)a::x+y
q)b::x*x
q)c::a+b
q).z.b                           / key = a name, value = the views that use it directly
x| `a`b                          / if x changes, a and b must be recalculated
y| ,`a
a| ,`c
b| ,`c
```

**`.z.s`: "this function"** (self), for recursion in an anonymous function:

```q
q){$[x=1;x;x*.z.s x-1]} 10       / factorial with no function name
3628800
```

- It's like a lambda calling itself. Each call uses stack, so very deep recursion fails with `'stack`.

**`.z.x` vs `.z.X`:**

```
>q trade.q -p 12345 -u 1 -b -MyParam foo
```

```q
q).z.X                           / everything, including q's own flags
"q"
"trade.q"
"-p"
"12345"
"-u"
,"1"
"-b"
"-MyParam"
"foo"
q).z.x                           / only YOUR extra arguments (q removes its own flags)
"-MyParam"
"foo"
```

- `.Q.opt .z.x` turns `-name value` arguments into a dictionary, like Python's `argparse`: `q t.q -size 3` → `` (enlist `size)!enlist enlist "3" ``.
- **Gotcha:** don't use single-letter names for your own arguments. `-n 3` is taken as a q flag and gives `'n invalid`.

**Handlers (event hooks).** Assign a function to change what q does. Restore the default with `\x .z.name`.

| Handler | Runs when | Default |
|---|---|---|
| `.z.pg` | a client sends a **sync** message (`h msg`) | `value` it |
| `.z.ps` | a client sends an **async** message (`neg[h] msg`) | `value` it |
| `.z.po` | a client **connects** (argument = its handle) | nothing |
| `.z.pc` | a client **disconnects** (argument = its handle) | nothing |
| `.z.pw` | a client logs in (`user; password`) → return `1b` (allow) or `0b` (refuse) | allow |
| `.z.ph` | an HTTP **GET** (a browser) | the built-in web page |
| `.z.pp` | an HTTP **POST** | none |
| `.z.pm` | an HTTP **OPTIONS** | none |
| `.z.ac` | HTTP single sign-on cookies; replaces `.z.pw` if set | none |
| `.z.ws` | a **WebSocket** message | none |
| `.z.wo` / `.z.wc` | a WebSocket **opens** / **closes** | nothing |
| `.z.pi` | you type a line at the console | evaluate it and show the result |
| `.z.ts` | the **timer** ticks (`\t`) | nothing |
| `.z.vs` | a **root global is assigned** | nothing |
| `.z.exit` | q is about to exit | nothing |
| `.z.pd` | `peach` needs worker processes (returns their handles) | |

- The `p` stands for **process** (`pg` = process get, `ps` = process set, `po` = open, `pc` = close).
- The order when a client connects: `-u` file check → `.z.pw` → `.z.po`.

**`.z.vs`: run something whenever a global changes** (like a property-change listener in Java):

```q
q)a:42
q)m:(1 2; 3 4)
q).z.vs:{0N!(x;y;value x)}       / x = the name, y = the index assigned, value x = the new value
q)a:43
(`a;();43)                       / whole variable assigned → index ()
q)m[0;0]:42
(`m;0 0;(42 2;3 4))              / only item [0;0] assigned → index 0 0
q)\x .z.vs                       / turn it off
```

**`.z.exit`: cleanup before quitting** (like a Java shutdown hook or Python's `atexit`):

```q
q).z.exit:{show x}               / x = the exit code
q)exit 43
43i                              / (\\ gives 0i)
```

- It **can't cancel** the exit. If the handler itself errors, the session pauses at the error (`q))`) instead of exiting.

**`.z.pi`: change how the console shows results:**

```q
q).z.pi:{-1 .Q.s1 value x}       / show every result on one line (the old pre-2.4 style)
q)\x .z.pi                       / back to normal
```

### Chapter 13 summary

| You want | q |
|---|---|
| to run a command from code | `system "p 5042"` (no backslash) |
| to list tables / functions / variables / views | `\a` / `\f` / `\v` / `\b` |
| to fix `..` truncation | `\c 50 200` |
| to time code | `\t expr`, `\t:n expr`, `\ts expr` (adds memory) |
| a repeating timer | `.z.ts:{...}` then `\t 1000`; stop with `\t 0` |
| to show more decimals | `\P 0` (display only) |
| repeatable random numbers | `\S seed` |
| memory use | `\w`; free memory with `.Q.gc[]` |
| to open a port | `\p 5042` or `q -p 5042` |
| to leave a paused function | `\` (and if the prompt disappears, `\` again) |
| to quit | `\\` or `exit 0` |
| the time now | `.z.p` (GMT) / `.z.P` (local) |
| script arguments | `.z.x` (yours), `.z.X` (everything) |
| to react to events | `.z.pg .z.ps .z.po .z.pc .z.pw .z.ts .z.vs .z.exit` |
| to remove a handler | `\x .z.name` |

## 14. Introduction to Kdb+

**kdb+ = q tables saved to disk and mapped back into memory.** This chapter covers how a q **database** is laid out on disk, from simplest to most scalable.

> The examples in this section are my own small versions of the book's examples, run in kdb+ 4.1 (the outputs are real). Paths are **relative** (`` `:db/... ``) because the book's `/data/...` needs admin rights on most machines.

**The big picture:** four ways to store a table, each adding one "dimension":

| Form | On disk | Use when | Limit |
|---|---|---|---|
| **serialized** (14.1) | **one file** | small tables (reference data) | must fit in memory |
| **splayed** (14.2) | **a folder**, one file per **column** | medium tables, many columns | each column must fit in memory |
| **partitioned** (14.3) | **a folder per date** (or month/year/int), each holding a splayed table | big time-series (trades, quotes) | you should always filter by date |
| **segmented** (14.4) | partitions spread over **several disks** | huge data, parallel I/O | more setup |

```
serialized        splayed            partitioned                segmented
db/               db/                db/                        db/par.txt → /disk1, /disk2
  t   (1 file)      sym                sym                      /disk1/2015.01.01/t/...
                    t/                 2015.01.01/t/.d p sym    /disk2/2015.01.02/t/...
                      .d                 2015.01.02/t/.d p sym
                      p  sym  ti         ...
```

- **Compared with SQL databases:** a kdb+ "database" is just **folders and files**. There's no server-side engine, no transactions (no `BEGIN`/`COMMIT`) and no row-level `UPDATE` on disk. Data is normally **appended** in time order and **read column by column**. That's why it's so fast for analytics on time series.

### 14.1 Tables in Memory and Serialization

### 14.1.1 Tables and Keyed Tables (recap)

- A table is a flipped column dictionary: `type` **98h**. A keyed table is a dictionary of two tables: **99h** (8.4).
- `meta t` shows column names, types, foreign keys and attributes.

### 14.1.2 Foreign Keys and Link Columns

**The goal:** make each row of one table "point to" a row of another, so you can write `ln.name` instead of doing a join every time. It's like a foreign key in SQL, or holding an object reference in Java (`score.employee.getName()`). q has **two ways** to do it.

**Way 1: Foreign key** (8.5). The target must be a **keyed** table, and q looks up the key values:

```q
q)emp:([eid:1001 1002 1003] name:`Prefect`Dent`Beeblebrox)    / KEYED on eid
q)fk:([] eid:`emp$1003 1001 1003; sc:126 36 92)               / `emp$ = "these are keys of emp"
q)select eid, eid.name, sc from fk
eid  name       sc
-------------------
1003 Beeblebrox 126
1001 Prefect    36
1003 Beeblebrox 92
```

**Way 2: Link column**, which just stores **the row number** in a normal (unkeyed) table:

```q
q)kemp:([] eid:1001 1002 1003; name:`Prefect`Dent`Beeblebrox)  / NOT keyed
q)td:([] eid:1003 1001 1003; sc:126 36 92)
```

```
kemp                        td
row  eid   name             eid   sc
 0   1001  Prefect          1003  126   → should point to row 2
 1   1002  Dent             1001  36    → should point to row 0
 2   1003  Beeblebrox       1003  92    → should point to row 2
```

Step by step:

```q
q)kemp[`eid]?td`eid        / 1. find (?) each eid's row in kemp
2 0 2
q)`kemp!kemp[`eid]?td`eid  / 2. tag the ints as "rows of kemp" (same syntax as an enumeration, 7.5)
`kemp!2 0 2
q)td:update ln:`kemp!kemp[`eid]?eid from td    / 3. add as a column
q)td
eid  sc  ln
-----------
1003 126 2                 / displays as plain row numbers
1001 36  0
1003 92  2
q)select eid, ln.name, sc from td      / 4. follow it like a foreign key
eid  name       sc
-------------------
1003 Beeblebrox 126
1001 Prefect    36
1003 Beeblebrox 92
q)kemp[`name] `long$td`ln              / what ln.name does by hand: index the column with 2 0 2
`Beeblebrox`Prefect`Beeblebrox
```

| | Foreign key | Link column |
|---|---|---|
| target must be | a **keyed** table | **any** table |
| stores | key positions (an enumeration) | **row numbers** |
| made with | `` `emp$values `` (q looks up the keys for you) | `` `kemp!kemp[`eid]?values `` (you do the lookup) |
| checks values exist | **yes**: `` `emp$9999 `` gives an error | **no** (see the gotcha below) |
| can point to its **own** table | no | **yes** (trees) |
| works on **splayed / partitioned** tables | no | **yes** |
| follow it with | `eid.name` | `ln.name` |

- **Why "works on disk" matters:** keyed tables can't be splayed (14.2.1), so foreign keys can't be used in an on-disk database. A link column is just a column of ints, so it splays like any other column. **On disk, link columns are how you connect tables.**

**Self-link: a tree in a table**. Each row points to its **parent row**:

```q
q)tree:([] id:0 1 2 3; name:`root`a`b`c; pid:`tree!0N 0 0 1)
q)tree
id name pid
-----------
0  root              / pid null = no parent
1  a    0            / a's parent is row 0 (root)
2  b    0
3  c    1            / c's parent is row 1 (a)
```

```
root
├── a
│   └── c
└── b
```

```q
q)select name, parent:pid.name, grandparent:pid.pid.name from tree    / follow the link twice
name parent grandparent
-----------------------
root
a    root
b    root
c    a      root
```

It's like `node.parent.parent.name`. A foreign key can't do this: the table would need to be keyed on itself while it's being built.

- **Gotcha: no checking.** A value that isn't in the target gives the **count** ("not found" = one past the end), so the link points nowhere. Following it gives **nulls**, not an error:

```q
q)`kemp!kemp[`eid]?1009      / 1009 doesn't exist
`kemp!3                      / kemp only has rows 0-2
```

- **32-bit limit:** link row numbers (like enumerations) are 32-bit ints, so at most about 2 billion target rows. That's another reason links stay inside one partition (14.3.10).

### 14.1.3 Serializing Tables

Any table or keyed table can be saved as **one file** with `set` (11.1.3). Foreign keys and links are saved too.

### 14.1.4 Operating on Serialized Tables

You can query the **file handle** directly, without loading it into a variable first:

```q
q)`:db0/t set ([] c1:1 2 3; c2:`a`b`c)
`:db0/t
q)select from `:db0/t where c1>1         / q reads the file, then queries it
c1 c2
-----
2  b
3  c
q)`:db0/t upsert (4;`d)                  / append a row to the file
`:db0/t
q)get `:db0/t
c1 c2
-----
1  a
2  b
3  c
4  d
```

- **The catch:** every operation **reads the whole file into memory** (and `upsert` rewrites it). That's fine for 10,000 rows, but useless for 1 billion.

### 14.1.5 The Database View

A serialized table is the "zero-dimensional" form: one file, not split up.

### 14.2 Splayed Tables

### 14.2.0 Splaying a Table

**Split the table vertically: one file per column** (a column store, like Parquet).

- Only the columns a query **uses** are read from disk.
- The columns are **memory-mapped**: q asks the OS to treat the file as memory, and only the pages actually touched are loaded. It's like Java's `MappedByteBuffer` or Python's `mmap`.
- The only "metadata" is the hidden **`.d`** file holding the column order (11.3).

### 14.2.1 Creating Splayed Tables

A **trailing `/`** on the handle means "splay it":

```q
q)`:db/t/ set .Q.en[`:db;] ([] ti:09:30:00 09:31:00; sym:`ibm`msft; p:101 33f)
`:db/t/
q)key `:db/t                    / one file per column, plus .d
`s#`.d`p`sym`ti
q)get `:db/t/.d
`ti`sym`p
```

**Rules:**
- Only **unkeyed** tables can be splayed. For a keyed table, unkey it first with `0!`.
- Columns must be **simple** (one type) or **compound** (a list of same-type lists, e.g. strings).
- **Symbol columns must be enumerated**, which is what `.Q.en` does (next section).

### 14.2.2 Splayed Tables with Symbol Columns

**Why enumerate?** On disk, a symbol column is stored as **int indexes** into one shared list of distinct symbols: the **`sym`** file in the database root (7.5).

```q
q)get `:db/sym                  / the shared symbol list
`ibm`msft
q)get `:db/t/sym                / the column: an enumeration over sym
`sym$`ibm`msft
```

- `.Q.en[`:db;] table`: for every symbol column, add any new symbols to `db/sym` and return the table with those columns enumerated. The `[`:db;]` with an empty second slot is a **projection** (6.4): "`.Q.en` with the root already filled in".
- **One `sym` file per database**, shared by every table. It only ever **grows**:

```q
q)`:db/t/ upsert .Q.en[`:db;] ([] ti:09:32:00; sym:enlist `aapl; p:enlist 99f)
`:db/t/
q)get `:db/sym
`ibm`msft`aapl                  / aapl added at the end; existing indexes never change
```

### 14.2.3 Nested Columns

A **nested** column holds **a list in every row**. The most common case is a column of **strings** (a string = a list of chars):

```q
q)s:([] id:1 2 3; note:("hello";"hi";"world!!"))
q)meta s
c   | t f a
----| -----
id  | j               / lowercase = simple column
note| C               / UPPERCASE C = each row is a list of chars = strings
```

| Column kind | Example | Splayable? |
|---|---|---|
| **simple** | `1 2 3`, `` `a`b`c `` | yes |
| **compound**: every row is a list of the **same** type | `("hello";"hi")`, `(1 2 3;4 5)` | yes |
| **general**: mixed types | `(1 2;`a`b)` | not in the book's version (your 4.1 allows it, but avoid it) |

**On disk, a compound column is two files:**

```q
q)`:db/s/ set ([] id:1 2 3; note:("hello";"hi";"world!!"))
`:db/s/
q)key `:db/s
`s#`.d`id`note`note#
```

```
note#  →  all characters joined:  h e l l o h i w o r l d ! !
note   →  where each row starts and ends in note#:  row 0 = 0..4, row 1 = 5..6, row 2 = 7..13
```

- It's like a book's text plus its table of contents, or an Apache Arrow string column (a data buffer plus offsets). q joins them back for you:

```q
q)get `:db/s/note
"hello"
"hi"
"world!!"
q)\l db
q)select from s where note like "h*"
id note
----------
1  "hello"
2  "hi"
```

**Symbol or string?**

| | Symbol column | String column |
|---|---|---|
| stored as | an **int** per row + the shared `sym` file (14.2.2) | the **characters** (two files) |
| comparing / grouping | **very fast** | slower |
| new distinct values | added to `sym` **forever** | no global cost |
| best for | **few distinct values, repeated a lot**: tickers, exchanges, currencies, `buy`/`sell` | **mostly unique** values: order IDs, comments, names, addresses |
| like | pandas `Categorical` / a Java `enum` | a plain `str` column / `List<String>` |

- **Sym file pollution:** every unique symbol stays in `sym` and in memory forever. Store a billion unique order IDs as symbols, and every load becomes slow and memory fills up. It's hard to undo (14.2.8).
- **When in doubt, use strings.** A string column that should have been symbols is a bit slow. A symbol column that should have been strings can cripple the database.

### 14.2.4 Basic Operations

**Load (map) the database** with `\l` on its **root** folder, or start q with it: `q db`.

```q
q)\l db                         / maps every table in db
q)t
ti       sym  p
-----------------
09:30:00 ibm  101
09:31:00 msft 33
09:32:00 aapl 99
q)meta t
c  | t f a
---| -----
ti | v
sym| s
p  | f
q)select from t where p>50      / select and exec work as usual
ti       sym  p
-----------------
09:30:00 ibm  101
09:32:00 aapl 99
q)t`p                           / symbol indexing works
101 33 99f
```

- Dot notation (`t.p`) doesn't work on a mapped splayed table, so use `` t`p `` or `select`.

### 14.2.5 Operations on a Splayed Directory

**Gotcha: `update` on a mapped table only changes the in-memory copy.** The disk isn't touched, and the change is gone when you reload:

```q
q)update p:0f from `t
`t
q)t
ti       sym  p
---------------
09:30:00 ibm  0
09:31:00 msft 0
09:32:00 aapl 0
q)\l .                          / reload from disk
q)t
ti       sym  p
-----------------
09:30:00 ibm  101               / the update is gone
09:31:00 msft 33
09:32:00 aapl 99
```

Some operations **do** work on the **folder handle** and change the disk:

```q
q)`p xasc `:t                   / sort ON DISK by p (rewrites every column file)
`:t
q)\l .
q)t
ti       sym  p
-----------------
09:31:00 msft 33
09:32:00 aapl 99
09:30:00 ibm  101
```

- Others that work on the folder handle: `upsert` (append) and applying an attribute (e.g. `` @[`:t; `sym; `p#] ``).

### 14.2.6 Appending

```q
q)`:db/t/ upsert .Q.en[`:db;] newrows     / append rows (enumerate symbols first!)
q)`t insert (10:00:00;`ibm;1f)            / insert doesn't work on a splayed table
'splay
```

- The usual pattern for loading a big file: read it in **chunks** and `upsert` each one (see `.Q.fs` in 14.5).

### 14.2.7 Manual Operations

Because a splayed table is just files, you can change it "by hand":

| Task | How |
|---|---|
| change a column | `` `:db/t/p set newvalues `` (same length!) |
| add a column | write the column file, then add its name to `.d`: `` `:db/t/.d set get[`:db/t/.d],`newcol `` |
| delete a column | remove its name from `.d`, then `hdel` the file |
| reorder columns | rewrite `.d` |

- **Gotcha:** none of these steps are **atomic** (all-or-nothing). Do them while **no one else is using** the database, and **back up first**. The `dbmaint.q` script from KX wraps these safely.

### 14.2.8 Working with sym Files

- **Merging two databases:** each has its own `sym`, so the same symbol can have **different indexes** in each. Before combining them, re-enumerate one database's symbol columns against the other's `sym`.
- **Cleaning a polluted `sym`:** rebuild it with only the symbols actually used, then re-enumerate **every** symbol column of **every** table.
- **Always back up the root first.** A broken `sym` file makes **every** symbol column in the database unreadable.

### 14.2.9 Splayed Tables with Link Columns

Create the link column before splaying (14.1.2). To add one later, build the row indexes yourself, write them as a new column file, and add the name to `.d`.

### 14.2.10 Query Execution on Splayed Tables

For `select p from t where sym=`ibm`:
1. q loads (maps) **only** the `sym` and `p` columns.
2. The `where` produces the list of matching rows.
3. Only those rows of `p` are read.

That's why splayed tables are fast for "few columns, many rows" queries.

### 14.3 Partitioned Tables

**Split the table horizontally too: one folder per date**, each holding a splayed table for that date's rows. This is the standard layout for market data.

### 14.3.1 Partitions

```
pdb/
  sym                       <- shared symbol list
  2015.01.01/t/.d p sym ti  <- that day's rows, splayed
  2015.01.02/t/...
  2015.01.03/t/...
```

- **Don't store the `date` column in the slices.** kdb+ makes a **virtual column** `date` from the folder names.

### 14.3.2 Partition Domain

- A database has **one** partition type: **date** (most common), **month**, **year**, or **long** (int). **Not symbols**: you can't partition by ticker. (Segments, 14.4, can split by symbol.)
- Partitions don't have to be consecutive. Holidays and weekends can simply be missing.

### 14.3.3 Creating Partitioned Tables

**By hand**: splay each day into its own folder:

```q
q)`:pdb/2015.01.01/t/ set .Q.en[`:pdb;] ([] ti:09:30:00 09:31:00; sym:`ibm`msft; p:101 33f)
`:pdb/2015.01.01/t/
q)`:pdb/2015.01.02/t/ set .Q.en[`:pdb;] ([] ti:09:30:00 09:31:00 09:32:00; sym:`ibm`msft`aapl; p:102 34 98f)
`:pdb/2015.01.02/t/
```

**The standard way, `.Q.dpft`** (**d**irectory, **p**artition, **f**ield, **t**able):

```q
q)t:([] ti:09:30:00 09:31:00; sym:`msft`ibm; p:35 103f)
q).Q.dpft[`:pdb; 2015.01.03; `sym; `t]   / save global t as the 2015.01.03 partition
`t
```

In one step, `.Q.dpft`:
- enumerates the symbols
- **sorts by `sym`** and puts the `` `p# `` (parted) attribute on it
- moves `sym` to be the first column
- writes the partition

This is what end-of-day jobs use.

```q
q)key `:pdb
`s#`2015.01.01`2015.01.02`2015.01.03`sym
```

### 14.3.4 Working with Partitioned Tables

```q
q)\l pdb
q)select from t
date       sym  ti       p
----------------------------
2015.01.01 ibm  09:30:00 101         / date = the virtual column from the folder names
2015.01.01 msft 09:31:00 33
2015.01.02 ibm  09:30:00 102
2015.01.02 msft 09:31:00 34
2015.01.02 aapl 09:32:00 98
2015.01.03 ibm  09:31:00 103         / this partition was written by .Q.dpft (sorted by sym)
2015.01.03 msft 09:30:00 35
q)meta t
c   | t f a
----| -----
date| d
sym | s   p                          / the p# attribute from .Q.dpft
ti  | v
p   | f
q)select from t where date=2015.01.02
date       sym  ti       p
----------------------------
2015.01.02 ibm  09:30:00 102
2015.01.02 msft 09:31:00 34
2015.01.02 aapl 09:32:00 98
```

- **The #1 rule: put the date condition FIRST in `where`:**

```q
select from t where date=2015.01.02, sym=`ibm     / good: opens one folder
select from t where sym=`ibm, date=2015.01.02     / bad: scans EVERY partition for ibm first
```

The `where` parts run left to right (9.3.3), and a date filter lets q skip whole folders. On a 10-year database that's about 2,500 folders vs 1.

**Things that work on a splayed table but NOT on a partitioned one:**

```q
q)exec sym from t                    / exec directly → error
'nyi                                 / "not yet implemented"
q)exec sym from select sym from t where date=2015.01.03    / fix: select first, then exec
`p#`sym$`p#`ibm`msft
q)t[0j]                              / indexing a row
'par
q)0#t
'par
```

**Handy globals after loading:**

```q
q).Q.pf                              / the partition field
`date
q).Q.pv                              / the partition values
2015.01.01 2015.01.02 2015.01.03
q)date                               / a variable with the same list
2015.01.01 2015.01.02 2015.01.03
```

### 14.3.5 Virtual Column `i`

**Gotcha: `i` (the row number) restarts at 0 in every partition.**

```q
q)select date, i, sym from t
date       x sym
-----------------
2015.01.01 0 ibm
2015.01.01 1 msft
2015.01.02 0 ibm                     / restarts at 0
2015.01.02 1 msft
2015.01.02 2 aapl
2015.01.03 0 ibm
2015.01.03 1 msft
q)select count i by date from t      / rows per day: a very common query
date      | x
----------| -
2015.01.01| 2
2015.01.02| 3
2015.01.03| 2
q).Q.ind[t; 2 3 4]                   / rows by ABSOLUTE position across all partitions
date       sym  ti       p
----------------------------
2015.01.02 ibm  09:30:00 102
2015.01.02 msft 09:31:00 34
2015.01.02 aapl 09:32:00 98
```

### 14.3.6 Query Execution on Partitioned Tables

For each query, q:
1. Uses the date condition to pick **which folders** to open (**partition pruning**).
2. In each folder, maps only the **columns used**.
3. Runs the query **per partition**.
4. **Combines** the results.

With worker threads (`q -s 4`), partitions are processed **in parallel**. This only helps if the work is CPU-heavy; if the disk is the bottleneck, more threads don't help (segments do, 14.4).

### 14.3.7 Map-Reduce

How can q compute `avg p` across partitions without loading everything at once? It splits the work into **map** (per partition) and **reduce** (combine):

```
avg p over 3 days:
  map:     day 1 → (sum=134, count=2)   day 2 → (sum=234, count=3)   day 3 → (sum=138, count=2)
  reduce:  (134+234+138) % (2+3+2)  =  506 % 7  =  72.29
```

**Gotcha:** you **can't** just average the daily averages (67, 78, 69), because the days have different row counts. q handles this for you.

```q
q)select avg p by sym from t        / correct across all partitions
sym | p
----| ---
aapl| 98
ibm | 102
msft| 34
```

- q does this automatically for: `count sum avg min max first last prd wavg wsum var dev cov cor` and others.
- For your **own** aggregate function, q can't split it. It loads all the needed data and applies the function once, which is slower and uses more memory.

### 14.3.8 Multiple Partitioned Tables

Several tables can share the partitions (e.g. `trade` and `quote` in each day's folder).

**Gotcha: every partition must contain every table.** q takes the table list from the **last** partition, so a table missing from it **disappears**:

```q
/ qdb/2015.01.01 has t and q, but qdb/2015.01.02 has only t
q)\l qdb
q)select from q
'q                                   / q doesn't exist!
q).Q.chk `:qdb                       / fill in empty slices where tables are missing
q)\l qdb
q)select from q
date       w
-------------
2015.01.01 10
2015.01.01 20
```

- `.Q.chk` copies the **empty schema** of each table into the partitions that lack it.

### 14.3.9 Other Partition Domain Types

The folder names set the type: `2015.01` = **month**, `2015` = **year**, `42` = **long**. The virtual column is named to match:

```q
/ mdb/2015.01/t/ and mdb/2015.02/t/
q)\l mdb
q)select from t where month=2015.02m        / the virtual column is "month"
month   v
---------
2015.02 3
2015.02 4
```

### 14.3.10 Partitioned Tables with Links

A link column must point to rows **in the same partition** (e.g. `trade` → `quote` for the same day).

### 14.4 Segmented Tables

### 14.4.1 Segments

**Spread the partitions over several disks**, so they can be read **in parallel**.

- The database root holds a **`par.txt`** file listing the segment folders, one per line.
- Each segment holds some of the partitions.

```
sdb/
  sym
  par.txt          ←  C:/.../seg1
                      C:/.../seg2
seg1/2015.01.01/t/...      (e.g. on disk 1)
seg2/2015.01.02/t/...      (e.g. on disk 2)
```

```q
q)`:seg1/2015.01.01/t/ set .Q.en[`:sdb;] ([] sym:`ibm`msft; p:101 33f)
q)`:seg2/2015.01.02/t/ set .Q.en[`:sdb;] ([] sym:`ibm`aapl; p:102 98f)
q)`:sdb/par.txt 0: ("C:/full/path/seg1"; "C:/full/path/seg2")
q)\l sdb
q)select from t                     / looks like ONE table
date       sym  p
-------------------
2015.01.01 ibm  101
2015.01.01 msft 33
2015.01.02 ibm  102
2015.01.02 aapl 98
q).Q.pd                             / the partition folders, across all segments
```

**Ways to split:**
- **by day:** alternate days on each disk
- **by symbol range:** A–M on disk 1, N–Z on disk 2, with the **same** dates on both
- **by exchange**, or any other split that suits the queries

**Gotcha:** segments must be **disjoint** (no row in two segments) and **complete** (no row missing). kdb+ doesn't check this.

### 14.4.2 Segmentation vs. Partitions

| | Partitions | Segments |
|---|---|---|
| purpose | **organize** data (by date) | **speed**: spread I/O over disks |
| location | folders **under the root** | folders **anywhere** (listed in `par.txt`) |
| split by | date / month / year / int only | anything, including symbols |
| virtual column | yes (`date`) | no |

They are used **together**: partitions inside segments.

### 14.4.3 Creating Segmented Tables

There's no built-in utility. You write a load script that sends each slice to the right segment (e.g. with `.Q.dpft` on that segment's folder), and writes `par.txt`.

### 14.4.4 Multiple Segmented Tables

Tables that share partitions can share segments. With a **symbol-range** split, `aj` (9.9.8) for the A–M symbols and for the N–Z symbols can run **in parallel**, on different disks.

### 14.4.5 Query Execution on Segmented Tables

The same map-reduce as 14.3.7, but the map runs **per segment, in parallel** (one worker thread per segment). To speed it up: more I/O channels (disks), more memory, more segments, more threads.

### 14.4.6 Balancing Threads and Cores

| Workload | Rule of thumb |
|---|---|
| I/O-bound (simple queries on lots of data) | n disks → n segments, n threads, n cores |
| mixed I/O + CPU | 2n segments and threads on n cores (one thread computes while another waits on disk) |

### 14.4.7 Sample Performance Data

The book shows timing output where `avg` splits into a per-partition map step and a final reduce step, with and without worker threads. The parallel version is much faster.

### 14.5 Utilities for Splaying and Partitioning

| Function | Does |
|---|---|
| `.Q.en[root;t]` | enumerate t's symbol columns against `root/sym` |
| `.Q.dpft[root;part;field;tname]` | write global table `tname` as partition `part`, sorted with `` `p# `` on `field` |
| `.Q.chk root` | add empty tables to partitions that are missing them |
| `.Q.fs[f;file]` | read a **huge text file in chunks** and call `f` on each chunk of lines |
| `.Q.ind[t;rows]` | get rows of a partitioned table by absolute index |
| `.Q.pv` / `.Q.pf` / `.Q.pd` | partition values / partition field / partition folders |
| `.Q.qp t` | is t partitioned? (`1b` partitioned, `0b` splayed, `0` in memory) |
| `.Q.view` | limit queries to a subset of partitions (e.g. hide old data) |

**`.Q.fs` for loading big CSVs**: never more than one chunk in memory:

```q
q)n:0; .Q.fs[{n+:count x}; `:big.csv]    / x = a list of lines
q)n
11                                       / 10 data rows + 1 header line
```

The real pattern looks like this (the chunks have no header line, so use `","`, not `enlist ","`):

```q
q).Q.fs[{`:db/t/ upsert .Q.en[`:db;] flip `a`b!("JF";",") 0: x}; `:big.csv]
```

### 14.6 Kdb+ Database

### 14.6.1 Comparing to an RDBMS

| | SQL database | kdb+ |
|---|---|---|
| tables are | unordered **sets** of rows | **ordered lists** (row order matters, e.g. time) |
| stored by | **row** | **column** |
| transactions | yes (`COMMIT`/`ROLLBACK`) | no |
| changes | `UPDATE`/`DELETE` anywhere | mostly **append-only**: today in memory, then written to disk at end of day |
| the engine | a separate server | q itself, just mapping files |

### 14.6.2 Physical Layout

A full database root can contain:

```
db/
  sym                 <- symbol list (14.2.2)
  config              <- other serialized values (loaded as variables, 11.1.3)
  init.q              <- scripts (run after the data is loaded)
  ref/                <- splayed tables (14.2)
  par.txt             <- segments (14.4), or...
  2015.01.01/         <- ...partitions (14.3)
```

### 14.6.3 Creating and Populating / Startup

When you start `q db` or run `\l db`, q looks at what's in the folder and loads **whatever it recognizes**: "Whatever it recognizes as its own, it does."

| Found in the root | q does |
|---|---|
| serialized files (`sym`, …) | loads each into a variable of that name |
| splayed table folders | maps them as tables |
| partition folders or `par.txt` | maps the partitioned tables |
| `.q` scripts | runs them, **last**, so they can use the data |

### 14.7 Putting It All Together

The book builds a complete example database in one script:
- serialized config values
- a splayed reference table
- partitioned `trade` and `quote` tables, written day by day with `.Q.dpft`
- a startup script

It then builds a segmented version using `par.txt` and several drives. The pattern to remember:

```q
/ end-of-day job, run every day
.Q.dpft[`:db; .z.d; `sym; `trade]     / save today's in-memory trade table as today's partition
delete from `trade                    / clear memory for tomorrow
```

### 14.8 There's No Place Like QHOME

### 14.8.1 The Environment Variables

| Variable | Meaning | Default |
|---|---|---|
| `QHOME` | where q finds **`q.k`** (its startup file) and **`q.q`** (your startup script) | `$HOME/q` (yours: `C:\q`) |
| `QLIC` | where the **license** file (`kc.lic`) is | `QHOME` |
| `QINIT` | a different startup script instead of `q.q` | `QHOME/q.q` |

- **`q.q`** runs at **every** startup, in the root context. It's like `.bashrc`, or Python's `PYTHONSTARTUP`. It's the place for `\c 50 200` (13.1.4) and your favorite helper functions. If it's missing, that's not an error.
- To check: `` getenv `QHOME ``. On this machine it returns `""` (not set), so q uses the default, `C:\q`.

### 14.8.2 Where q Looks for Files

- At startup, the current folder is wherever you ran `q` from.
- **Loading a database changes the current folder** to the database root. This matters for relative paths, and for `-u` (13.2.17), which limits clients to files under that folder.
- For a file name **without a path** (`\l x.q`), q searches the **current folder**, then **QHOME**, then your **home folder**.

### Chapter 14 summary

| You want | q |
|---|---|
| to save a small table | `` `:db/t set t `` |
| to splay a table | `` `:db/t/ set .Q.en[`:db;] t `` |
| to append to a splayed table | `` `:db/t/ upsert .Q.en[`:db;] rows `` |
| to write a date partition | `` .Q.dpft[`:db; 2015.01.01; `sym; `t] `` |
| to load a database | `q db` or `\l db`; reload with `\l .` |
| to query fast | `where date=..., sym=...` (date FIRST) |
| rows per day | `select count i by date from t` |
| to exec on a partitioned table | `exec ... from select ... from t where date=...` |
| to fix missing tables | `` .Q.chk `:db `` |
| to load a huge CSV | `.Q.fs[{...upsert...}; `:file.csv]` |
| to spread over disks | `par.txt` in the root (segments) |
| a startup script | `q.q` in QHOME (`C:\q\q.q`) |

## Misc

### `cut`

```q
q)3 cut til 10              / atom → pieces of that size (the last one may be short)
0 1 2
3 4 5
6 7 8
,9
q)0 3 7 cut til 10          / list of indices → split at those positions
0 1 2
3 4 5 6
7 8 9
q)d:`a`b`c!10 20 30
q)`a`c cut d                / keys + dict → remove those keys (same as `a`c _ d)
b| 20
```

### Each `'` (pairwise, like zip)

```q
q)("abc"; "uv"),("de"; "xyz")      / plain , joins WHOLE lists
"abc"
"uv"
"de"
"xyz"
q)("abc"; "uv"),'("de"; "xyz")     / ,' joins item by item
"abcde"
"uvxyz"
q)2 3#'("abcde"; "fghij")          / works with any binary function
"ab"
"fgh"
q){x*y}'[1 2 3; 10 20 30]
10 40 90
```

- `+` doesn't need `'`, because it's already atomic (pairwise). `'` gives non-atomic functions like `,` and `#` that same behaviour.
- The lengths must match (`'length` otherwise). An atom is reused for every item.
- In Python: `[a + b for a, b in zip(left, right)]`.

### Atomic functions (why q is a "vector language")

An atomic function goes **inside** any structure down to the atoms, applies itself there and **keeps the shape**, with no loop needed.

```q
q)neg 5
-5
q)neg 1 2 3
-1 -2 -3
q)neg (1 2 3; 4 5)             / nested: goes one level deeper
-1 -2 -3
-4 -5
q)neg `a`b!(1 2; 3)            / dictionary: applies to the values
a| -1 -2
b| -3
q)prices:100 101 99 102
q)prices*1.1                   / every item at once
110 111.1 108.9 112.2
q)prices>100
0101b
```

- Most operators are atomic (`+ - * % = < > neg abs sqrt not ...`), so q works on whole lists by default. It's like numpy.
- They're **not** atomic when they use the whole list at once: aggregates like `count` and `sum`, and join `,`. Use `each` or `'` for those.

### Cross product and `raze`

**Cross product:** every left item paired with every right item, m×n results. It's Python's `itertools.product` or SQL's `CROSS JOIN`.

```q
q)1 2 3 cross 10 20
1 10
1 20
2 10
2 20
3 10
3 20
q)1 2 3,/:\:10 20                  / by hand: for each LEFT, join with each RIGHT
1 10 1 20
2 10 2 20
3 10 3 20
q)0N!1 2 3,/:\:10 20               / really nested one level too deep
((1 10;1 20);(2 10;2 20);(3 10;3 20))
q)raze 1 2 3,/:\:10 20             / raze removes the extra level → same as cross
1 10
1 20
2 10
2 20
3 10
3 20
q)raze 1 2 3,\:/:10 20             / swap the iterators → grouped by the right value
1 10
2 10
3 10
1 20
2 20
3 20
q)`AAPL`MSFT cross 2024.01.01 2024.01.02   / every stock × every day
`AAPL 2024.01.01
`AAPL 2024.01.02
`MSFT 2024.01.01
`MSFT 2024.01.02
q)"ab" cross "xy"
"ax"
"ay"
"bx"
"by"
q)([] sym:`AAPL`MSFT) cross ([] dt:2024.01.01 2024.01.02)   / tables: every row × every row
sym  dt
---------------
AAPL 2024.01.01
AAPL 2024.01.02
MSFT 2024.01.01
MSFT 2024.01.02
```

- Read `,/:\:` from the inside out: `,` becomes `,/:` (each right), which becomes `,/:\:` (then each left).

**`raze`** is `,/`: it puts `,` between the items and removes **one** level of nesting (like `+/` puts `+` between them).

```q
q)raze (1 2; 3 4 5; 6)
1 2 3 4 5 6
q)(,/) (1 2; 3 4 5; 6)
1 2 3 4 5 6
q)x:((1 2; 3 4); (5 6; 7 8))
q)raze x                           / one level only
1 2
3 4
5 6
7 8
q)raze raze x
1 2 3 4 5 6 7 8
q)raze/[x]                         / converge: flatten any depth
1 2 3 4 5 6 7 8
q)raze ("ab"; "cd"; "e")
"abcde"
q)raze `a`b!(1 2; 3 4 5)           / dictionary → its values joined
1 2 3 4 5
q)raze {x#x} each 1 2 3            / raze after each = flatMap
1 2 2 3 3 3
```
