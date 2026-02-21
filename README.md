<!DOCTYPE html>


<div class="container">

<h1>📦 DRDO Inventory Management System</h1>

<h2>📌 Project Description</h2>
<p>
DRDO Inventory Management System is a web-based application developed using ASP.NET Core 
that helps manage inventory items efficiently. It allows users to add, update, delete, 
and track inventory records using a lightweight SQLite database.
</p>

<h2>🚀 Features</h2>
<ul>
    <li>Add New Inventory Items</li>
    <li>Update Existing Items</li>
    <li>Delete Items</li>
    <li>View Inventory List</li>
    <li>Search Functionality</li>
    <li>SQLite Database Integration</li>
</ul>

<h2>🛠️ Tech Stack</h2>
<ul>
    <li><strong>Framework:</strong> ASP.NET Core</li>
    <li><strong>Language:</strong> C#</li>
    <li><strong>Database:</strong> SQLite (drdo_inventory.db)</li>
    <li><strong>IDE:</strong> Visual Studio</li>
</ul>

<h2>📂 Project Structure</h2>
<pre>
DRDOInventory/
│
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
├── drdo_inventory.db
├── DRDOInventory.csproj
└── DRDOInventory.sln
</pre>

<h2>⚙️ Installation & Setup</h2>
<ol>
    <li>Clone the repository</li>
    <li>Open DRDOInventory.sln in Visual Studio</li>
    <li>Restore dependencies using <code>dotnet restore</code></li>
    <li>Run the application using <code>dotnet run</code> or press F5</li>
</ol>

<h2>🔌 Database Configuration</h2>
<p>Connection string in appsettings.json:</p>

<pre>
"ConnectionStrings": {
    "DefaultConnection": "Data Source=drdo_inventory.db"
}
</pre>

<h2>🎯 Future Enhancements</h2>
<ul>
    <li>User Authentication</li>
    <li>Role-based Access Control</li>
    <li>Export to Excel/PDF</li>
    <li>Low Stock Alerts</li>
    <li>REST API Integration</li>
</ul>

<footer>
Developed by Anand KumaR Jha | B.Tech – Information Technology
</footer>

</div>

</body>
</html>
