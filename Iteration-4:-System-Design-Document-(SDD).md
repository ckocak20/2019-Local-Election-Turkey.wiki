
<h1>1.Introduction</h1>

<h2>1.1 Purpose</h2>
<p>The purpose of the Software Design Document (SDD) is providing of project titled as “Local
Election Turkey 2019 ”.</p>
<p>First of all our purpose, to obtain information from the internet through surveys and to estimate the
results of 2019 local elections.</p>
<p>People can't get enough information about local elections. There are a few sites that provide
information, but they do it sideways. We decided also to do it impartially. </p>

<h2>1.2 Design Goals</h2>
<p>There will be a screen for voting. User has to be registered to voting system. After they voted, they
can see the results.</p>

<h2>1.3 Definitions, Acronyms, and Abbreviations</h2>
<h2>1.4 Oveview</h2>
<p>Detailed information of the remaining parts content is clarified completely in this part. This part
(SDD’s Introduction) is a architectural design section which represents information about the
development phase of the project. In this section, detailed explanations were identified about Class
Diagram. On the other side of architectural design, user types which are related with project were
explained. Basically, short explanations were identified about given authorizatioıns and
permissions. Also, there are some brief information about security countermeasures and presented
properties. </p>

<h1>2.Current Software Architecture</h1>
<p>For developing the project, we decided to use C# programming language for Interface & Backend
side. We will use Chart/Graph and Live Charts Libraries for online charting and graphing datas. We
will use Microsoft SQL Server for getting and keeping data safely.</p>

<h3>There is UML Use Case diagram:</h3>

<a href="https://ibb.co/M7p9S0H"><img src="https://i.ibb.co/KW7mhvg/data.jpg" alt="data" border="0"></a><br />
<h1>3.Proposed Software Architecture</h1>
<h2>3.1 Overview</h2>
<p>User opens application, there are 2 options first is for vote, second is for see the results. There will
be a screen for select your city and county and then there will be vote “screen 1” for local selection,
the user come across the local candidates. “Screen 2” for city selection. The user come across the
city candidates. There will be a Result screen. The most recent screen will be the results. The user
will be able to see general statisctics. The user can continue operations with back or exit keys. </p>
<h2>3.2 Subsystem Decomposition</h2>
<p>Those 4 screens that’s what we mention 3.1(Overview) our subsystems. </p>
<h2>3.3 Hardware/Software Mapping</h2>
<h3>UI Sketches:</h3>
<table border = "2">
<tr>
<td><a href="https://imgbb.com/"><img src="https://i.ibb.co/g9Cyhry/HomePage.jpg" alt="HomePage" border="0"></a></td>
<td><a href="https://imgbb.com/"><img src="https://i.ibb.co/j64n43F/Choose-City.jpg" alt="Choose-City" border="0"></a></td>
<td><a href="https://imgbb.com/"><img src="https://i.ibb.co/VNtPV9J/vote-Local.jpg" alt="vote-Local" border="0"></a></td>
</tr>
<tr>
<td><a href="https://imgbb.com/"><img src="https://i.ibb.co/xJc5nWf/voteCity.jpg" alt="voteCity" border="0"></a></td>
<td><a href="https://imgbb.com/"><img src="https://i.ibb.co/CKMj82L/Result-For-Local.jpg" alt="Result-For-Local" border="0"></a></td>
</tr>
</table>

<h1>4.Subsystem Services</h1>
<h2>4.1 Glossary</h2>
<table border = "1">
<tr>
<td>Database</td>
<td>MS SQL for Keeping Infos & Votes</td>
</tr>

<tr>
<td>UML Use Case Diagram</td>
<td></td>
</tr>

<tr>
<td>C# .net framework - Chart/Graph Library - LiveCharts Library</td>
<td>Backend Coding</td>
</tr>
<tr>
	<td>Git & Github for Source Control - Visual Studio Code for editing code.</td>
	<td>Other tools to code well.</td>
</tr>

</table>
<h1>5.Database Design</h1>
<a><img src="https://i.ibb.co/YdCmLkv/database.png" alt="database" border="1"></a><br />
<h1>GUI</h1>
<table border = "2">
<tr>
<td><a href="https://ibb.co/XtYrQtT"><img src="https://i.ibb.co/XtYrQtT/p1.png" alt="p1" border="0"></a></td>
<td><a href="https://ibb.co/TrWCtBx"><img src="https://i.ibb.co/TrWCtBx/p2.png" alt="p2" border="0"></a></td>
<td><a href="https://ibb.co/D71JRZN"><img src="https://i.ibb.co/D71JRZN/p3.png" alt="p3" border="0"></a> </td>
</tr>
<tr>
<td><a href="https://ibb.co/xgqVTXh"><img src="https://i.ibb.co/xgqVTXh/p4.png" alt="p4" border="0"></a> </td>
<td><a href="https://ibb.co/hdrZtkv"><img src="https://i.ibb.co/hdrZtkv/p5.png" alt="p5" border="0"></a></td>
</tr>
</table>
<p>(Still not complete)</p>