https://techthoughts.info/ps1-should-you-learn-powershell/
-Let's start with the obvious question. What is PowerShell? PowerShell is a command-line shell interface made by Microsoft that enables system administrators and power users to manage computers from the command line. PowerShell is also a scripting language, built on .NET which can be used for automating administrative tasks and configuration management.

-PowerShell tasks are generally performed using cmdlets (pronounced command-lət) which can perform a wide variety of actions. These cmdlets can PowerShell is a fantastically powerful language that can do great things for your environment, and your career. While your counterparts are performing manual steps, the automation capabilities of PowerShell can have you accomplishing similar tasks in a fraction of the time. It can be the difference between an initiative taking weeks vs minutes.

Manual repetitive steps are also prone to mistakes. PowerShell can test outcomes and ensure accuracy for every initiative. Better still, it’s versatility and availability on so many platforms mean you only have to learn it once and can apply it everywhere.

Here’s my top 5 reasons why you should learn PowerShell.

Automation – you’ll be faster.
Accuracy – reduce mistakes.
Versatility – learning once enhances you everywhere.
Community – PowerShell has one of the most connected and welcoming communities in tech. Plugging into it will only help you become a better admin/engineer.
Relevant – PowerShell continues to grow and be adopted. If you’re not learning it, you won’t remain competitive in the job market perform something as simple as evaluating the size of a file, to spinning up hundreds of servers in the cloud.


https://www.theregister.com/2019/02/26/malware_ibm_powershell/

-Who needs malware? IBM says most hackers just PowerShell through boxes now, leaving little in the way of footprints
[79 ](https://forums.theregister.com/forum/all/2019/02/26/malware_ibm_powershell/)comment bubble on white
Direct-to-memory attacks now account for 57 per cent of hacks, apparently

-This [according to](https://newsroom.ibm.com/2019-02-26-IBM-X-Force-Report-Ransomware-Doesnt-Pay-in-2018-as-Cybercriminals-Turn-to-Cryptojacking-for-Profit) researchers with IBM's X-Force, who found that in 2018 just 43 per cent of the attacks it analyzed utilized any sort of locally installed files. Rather, the hackers utilized PowerShell scripts to execute their dirty deeds in memory without significantly touching file systems, if at all.

https://www.youtube.com/watch?v=fe5Mbszdu9M

https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7

-PowerShell is a cross-platform task automation solution made up of a command-line shell, a scripting language, and a configuration management framework. PowerShell runs on Windows, Linux, and macOS.

https://docs.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7

https://ss64.com/ps/syntax-variables.html

((--How-to: Variables and Operators (add, subtract, divide...)
In PowerShell, all variable names start with the “$” character.
Creating a new variable can be done in several ways:

$MyVariable = SomeValue
$MyVariable = "Some String Value"
[[DataType](https://ss64.com/ps/syntax-datatypes.html)]$MyVariable = SomeValue
[New-Item](https://ss64.com/ps/new-item.html) Variable:\MyVariable -value SomeValue
[New-Variable](https://ss64.com/ps/new-variable.html):\MyVariable -value SomeValue

Multiple variables can be initialised in a single line, this will create var1 and var2:

$var2=($var1=1)+1

Variable names containing punctuation, can be handled with the syntax ${MyVari@ble} = SomeValue
However if the braces ${ } contain a colon ":" then PowerShell will treat the variable as a PATH and store the values directly in that file.
${C:\some_file.txt} = SomeValue

Operators allow you to assign a value to the variable, or perform mathematical operations:

  Operator   Description

     = n     Equals n
    += n     Increase value by n (for strings will append n to the string)
    -= n     Decrease the value by n
    *= n     Multiply the value by n (for strings, duplicate the string n times)
    /= n     Divide the value by n
    %= n     Divide the value by n and assign the remainder (modulus)

  Arithmetic operators:

    + Add, - Subtract, * Multiply, / Divide, % Mod(Remainder from a division)

  The [.NET Math library](https://ss64.com/ps/syntax-math.html) adds more options such as Round(), Ceiling(), Max(), Min() etc
PowerShell will follow normal arithmetic [precedence](https://www.mathsisfun.com/operation-order-bodmas.html) working left to right, [parentheses](https://ss64.com/ps/syntax-operators.html) can be used override this.

Examples
$myPrice = 128
$myPrice += 200
$myItem = "Barbecue grill"
$myDescription = $myItem + " $ " + $myPrice

$CastAsString = "55"
$yesterday = get-date((get-date).addDays(-1)) -format yyyyMMdd
$myHexValue = 0x10
$myExponentialValue = 6.5e3

Strongly typed
Forcing the correct [Data Type](https://ss64.com/ps/syntax-datatypes.html) can prevent/trap errors in later calculations.
[int]$myPrice = 128
[string]$myDescription = "Barbecue grill"
[string]$myDescription = 123
[string]$myDate = (get-date).ToString("yyyyMM")
$([DateTime] "12/30/2009")
$([DateTime]::Now)
[datetime]$start_date=[datetime]::now.date.addDays(-5)

When creating strongly typed variables it can be helpful to indicate the datatype in the variable name: $strProduct or $intPrice

Validation
In PowerShell V3.0, you can specify a range of valid attributes for any variable:

PS C:\> [ValidateRange(1,10)] [int]$x = 1 
PS C:\>  $x = 11
The variable cannot be validated because the value 11 is not a valid value for the x variable.
At line:1 char:1 + $x = 11 
[Array](https://ss64.com/ps/syntax-arrays.html) variables:
$myArray = "The", "world", "is", "everlasting"

PowerShell can also assign values to multiple variables:

$varX, $varY = 64
$varA, $varB, $varC = 1, 2, 3

That will assign 1 to $varA, 2 to $varB, and 3 to $varC.

Script blocks
An entire [script block](https://ss64.com/ps/syntax-scriptblock.html) can be stored in a variable: $myVar = { a bunch of commands }
Then [run/call the script using &](https://ss64.com/ps/syntax-run.html)
PS C:\> & $myVar

You can take this one step further and turn the script block into a [Function or Filter](https://ss64.com/ps/syntax-functions.html).

Reserved Words
The following may not be used as variable identifiers (unless surrounded in quotes)
break, continue, do, else, elseif, for, foreach, function, filter, in, if, return, switch, until, where, while.

“Most variables can show either an upward trend or a downward trend, depending on the base year chosen” ~ Thomas Sowell

