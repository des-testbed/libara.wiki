This wiki page describes the (code) style guide for the ARA-SIM project. The [Google Style Guide][2] for C++ might be a good starting point ...

## Indent
We use 4 Spaces per level of indentation. 

## Naming Conventions

<table>
<th>Type</th>
<th>Rules for Naming</th>
<th>Examles</th>
<tr>
    <td><b>Classes<br>Interfaces</b></td>
    <td>Class names should always be nouns in mixed case with the first letter of each word capitalized. Try to keep the names as descriptive as possible. Pure virtual interface classes shall <b>not</b> include the word interface or be prepended with an <code>I</code>. Abstract classes on the other hand can contain the word <code>Abstract</code> at the beginning if it seems reasonable.</td>
    <td>RoutingTable<br>AbstratARAClient</td>
</tr>
<tr>
    <td><b>Methods</td>
    <td>Method names should always start with a verb and have the rest of the name in mixed case with the first letter in lower case.</td>
    <td>run<br>updatePheromoneValues</td>
</tr>
<tr>
    <td><b>Variables</td>
    <td>All non static variables shall begin with a lower case letter and have the rest of the name in mixed case. Try to keep the names as meaningful as possible. All variable names should be enough to understand what this variable stands for. Long variable names are absolutely allowed to reach this goal. One-character variable names should be avoided except for temporary "throwaway" variables. Common names for temporary variables are i, j, k, m, and n</td>
    <td>timeInSeconds<br>destination<br>evaporationFactor<br>i</td>
</tr>
<tr>
    <td><b>Constants</td>
    <td>The names of (class) constants should be all uppercase with words separated by underscores ("_").</td>
    <td>MAGIC_NUMBER = 1<br>USE_SPECIAL_MODE=false</td>
</tr>
</table>


## Statements

### Simple Statements
Each line should contain at most one statement.

### Conditional Statements
The if-else class of statements should have the following form:

```c++
if (condition) {
    statements;
}

if (condition) {
    statements;
} else {
    statements;
}

if (condition) {
    statements;
} else if (condition) {
    statements;
} else {
    statements;
}
```

Note: if statements always use braces, `{}`. Do not use the following error-prone form:

```c++
if (condition) //AVOID! THIS OMITS THE BRACES {}!
    statement;
```

## Pointers
Avoid the usage of NULL. Bjarne Stroustroup explained it briefly over [here][1]. The new C++ standard introduces a typesafe variant of NULL called nullptr. Use nullptr over NULL.

[1]: http://www.stroustrup.com/bs_faq2.html#null

## Exceptions

[2]: http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml