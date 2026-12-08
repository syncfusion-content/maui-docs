---
layout: post
title: Export to Excel in .NET MAUI Tree Grid | Syncfusion®
description: Learn how to export data from Syncfusion® .NET MAUI Tree Grid to Excel, including hierarchy outlining, styling, formatting, and export events.
platform: MAUI
control: SfTreeGrid
documentation: ug
appliesto: UI Component Suite
keywords : maui tree grid, maui treegrid, maui grid, grid maui, .net maui treegrid, .net maui tree grid, .net maui export to excel, maui treegrid export to excel, treegrid excel export
---

# Export to Excel in .NET MAUI Tree Grid

The [.NET MAUI Tree Grid](https://www.syncfusion.com/maui-controls/maui-treegrid) ([SfTreeGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html)) supports exporting its hierarchical data to an Excel worksheet. The exported worksheet keeps the tree order of the nodes, and the hierarchy can be expanded and collapsed in Excel by using its native row outline. You can customize the exported worksheet by excluding columns, applying styles, controlling row heights and column widths, exporting from a specific row and column, and handling the export events.

To export the SfTreeGrid to an Excel file, install the following NuGet package:

<table>
<tr>
<th> Project </th>
<th> Required package </th>
</tr>
<tr>
<td> .NET MAUI </td>
<td> Syncfusion.Maui.TreeGridExport</td>
</tr>
</table>

The export classes are available in the `Syncfusion.Maui.TreeGrid.Exporting` namespace.

## Implement SaveService Class

Create a platform-agnostic SaveService class in your portable project with partial methods that will be implemented for each platform (Windows, Android, iOS, MacCatalyst). This helper class handles saving and viewing Excel files across all platforms.

### Step 1: Create the Base SaveService Class

Add a new class file named `SaveService.cs` to your portable project root and add the following code:

{% tabs %}
{% highlight c# %}
namespace GettingStarted
{
  public partial class SaveService
  {
    //Method to save document as a file and view the saved document.
    public partial void SaveAndView(string filename, string contentType, MemoryStream stream);
  }
}
{% endhighlight %}
{% endtabs %}

### Step 2: Implement Windows Platform

Add a new partial class file named `SaveService.cs` under `Platforms/Windows/` directory to save and view Excel documents on Windows:

{% tabs %}
{% highlight c# %}
using Microsoft.Maui.Controls;
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Windows.Storage;
using Windows.Storage.Pickers;
using Windows.Storage.Streams;
using Windows.UI.Popups;

namespace GettingStarted
{
    public partial class SaveService
    {
        public async partial void SaveAndView(string filename, string contentType, MemoryStream stream)
        {
            StorageFile stFile;
            string extension = Path.GetExtension(filename);
            //Gets process windows handle to open the dialog in application process. 
            IntPtr windowHandle = System.Diagnostics.Process.GetCurrentProcess().MainWindowHandle;
            if (!Windows.Foundation.Metadata.ApiInformation.IsTypePresent("Windows.Phone.UI.Input.HardwareButtons"))
            {
                //Creates file save picker to save a file. 
                FileSavePicker savePicker = new();
                if (extension == ".xlsx")
                {
                    savePicker.DefaultFileExtension = ".xlsx";
                    savePicker.SuggestedFileName = filename;
                    //Saves the file as xlsx file.
                    savePicker.FileTypeChoices.Add("XLSX", new List<string>() { ".xlsx" });
                }
               
                WinRT.Interop.InitializeWithWindow.Initialize(savePicker, windowHandle);
                stFile = await savePicker.PickSaveFileAsync();
            }
            else
            {
                StorageFolder local = ApplicationData.Current.LocalFolder;
                stFile = await local.CreateFileAsync(filename, CreationCollisionOption.ReplaceExisting);
            }
            if (stFile != null)
            {
                using (IRandomAccessStream zipStream = await stFile.OpenAsync(FileAccessMode.ReadWrite))
                {
                    //Writes compressed data from memory to file.
                    using Stream outstream = zipStream.AsStreamForWrite();
                    outstream.SetLength(0);
                    //Saves the stream as file.
                    byte[] buffer = stream.ToArray();
                    outstream.Write(buffer, 0, buffer.Length);
                    outstream.Flush();
                }
                //Create message dialog box. 
                MessageDialog msgDialog = new("Do you want to view the document?", "File has been created successfully");
                UICommand yesCmd = new("Yes");
                msgDialog.Commands.Add(yesCmd);
                UICommand noCmd = new("No");
                msgDialog.Commands.Add(noCmd);

                WinRT.Interop.InitializeWithWindow.Initialize(msgDialog, windowHandle);

                //Showing a dialog box. 
                IUICommand cmd = await msgDialog.ShowAsync();
                if (cmd.Label == yesCmd.Label)
                {
                    //Launch the saved file. 
                    await Windows.System.Launcher.LaunchFileAsync(stFile);
                }
            }
        }
    }
}
{% endhighlight %}
{% endtabs %}

### Step 3: Implement Android Platform

Add a new partial class file named `SaveService.cs` under `Platforms/Android/` directory to save and view Excel documents on Android:

{% tabs %}
{% highlight c# %}
using Android.Content;
using Android.OS;
using Java.IO;
using System;
using System.IO;
using System.Threading.Tasks;

namespace GettingStarted
{
    public partial class SaveService
    {
        public partial void SaveAndView(string filename, string contentType, MemoryStream stream)
        {
            string exception = string.Empty;
            string? root = System.Environment.GetFolderPath(System.Environment.SpecialFolder.MyDocuments);

            Java.IO.File myDir = new(root + "/Syncfusion");
            myDir.Mkdir();

            Java.IO.File file = new(myDir, filename);

            if (file.Exists())
            {
                file.Delete();
            }

            try
            {
                FileOutputStream outs = new(file);
                outs.Write(stream.ToArray());

                outs.Flush();
                outs.Close();
            }
            catch (Exception e)
            {
                exception = e.ToString();
            }
            if (file.Exists())
            {

                if (Build.VERSION.SdkInt >= Android.OS.BuildVersionCodes.N)
                {
                    var fileUri = AndroidX.Core.Content.FileProvider.GetUriForFile(Android.App.Application.Context, Android.App.Application.Context.PackageName + ".provider", file);
                    var intent = new Intent(Intent.ActionView);
                    intent.SetData(fileUri);
                    intent.AddFlags(ActivityFlags.NewTask);
                    intent.AddFlags(ActivityFlags.GrantReadUriPermission);
                    Android.App.Application.Context.StartActivity(intent);
                }
                else
                {
                    var fileUri = Android.Net.Uri.Parse(file.AbsolutePath);
                    var intent = new Intent(Intent.ActionView);
                    intent.SetDataAndType(fileUri, contentType);
                    intent = Intent.CreateChooser(intent, "Open File");
                    intent!.AddFlags(ActivityFlags.NewTask);
                    Android.App.Application.Context.StartActivity(intent);
                }

            }
        }
    }
}
{% endhighlight %}
{% endtabs %}

Create a new XML file named `file_paths.xml` under `Platforms/Android/Resources/xml/` directory and add the following code:

{% tabs %}
{% highlight XAML %}
<?xml version="1.0" encoding="UTF-8" ?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
   <external-path name="external_files" path="."/>
</paths>
{% endhighlight %}
{% endtabs %}

Add the FileProvider configuration to the `AndroidManifest.xml` file located under `Platforms/Android/`:

{% tabs %}
{% highlight XAML %}
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
  
	<application android:allowBackup="true" android:icon="@mipmap/appicon" android:roundIcon="@mipmap/appicon_round" android:supportsRtl="true">
		<provider
        android:name="androidx.core.content.FileProvider"
        android:authorities="${applicationId}.provider"
        android:exported="false"
        android:grantUriPermissions="true">
			<meta-data
				android:name="android.support.FILE_PROVIDER_PATHS"
				android:resource="@xml/file_paths" />
		</provider>
	</application>
	<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
	<uses-permission android:name="android.permission.INTERNET" />
</manifest>
{% endhighlight %}
{% endtabs %}

### Step 4: Implement iOS Platform

Add a new partial class file named `SaveService.cs` under `Platforms/iOS/` directory to save and view Excel documents on iOS:

{% tabs %}
{% highlight c# %}
using QuickLook;
using System;
using System.IO;
using System.Threading.Tasks;
using UIKit;

namespace GettingStarted
{
    public partial class SaveService
    {
        public partial void SaveAndView(string filename, string contentType, MemoryStream stream)
        {
            string exception = string.Empty;
            string path = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
            string filePath = Path.Combine(path, filename);
            try
            {
                FileStream fileStream = File.Open(filePath, FileMode.Create);
                stream.Position = 0;
                stream.CopyTo(fileStream);
                fileStream.Flush();
                fileStream.Close();
            }
            catch (Exception e)
            {
                exception = e.ToString();
            }
            if (contentType != "application/html" || exception == string.Empty)
            {
                //Added this code to resolve the warning thrown when CI compiles.
                UIViewController? currentController = UIApplication.SharedApplication.ConnectedScenes.OfType<UIWindowScene>().SelectMany(scene => scene.Windows).FirstOrDefault(window => window.IsKeyWindow)!.RootViewController;
                while (currentController!.PresentedViewController != null)
                    currentController = currentController.PresentedViewController;

                QLPreviewController qlPreview = new();
                QLPreviewItem item = new QLPreviewItemBundle(filename, filePath);
                qlPreview.DataSource = new PreviewControllerDS(item);
                currentController.PresentViewController((UIViewController)qlPreview, true, null);
            }
        }
    }

    public class QLPreviewItemFileSystem : QLPreviewItem
    {
        readonly string _fileName, _filePath;

        public QLPreviewItemFileSystem(string fileName, string filePath)
        {
            _fileName = fileName;
            _filePath = filePath;
        }

        public override string PreviewItemTitle
        {
            get
            {
                return _fileName;
            }
        }
        public override NSUrl PreviewItemUrl
        {
            get
            {
                return NSUrl.FromFilename(_filePath);
            }
        }
    }

    public class QLPreviewItemBundle : QLPreviewItem
    {
        readonly string _fileName, _filePath;
        public QLPreviewItemBundle(string fileName, string filePath)
        {
            _fileName = fileName;
            _filePath = filePath;
        }

        public override string PreviewItemTitle
        {
            get
            {
                return _fileName;
            }
        }
        public override NSUrl PreviewItemUrl
        {
            get
            {
                var documents = NSBundle.MainBundle.BundlePath;
                var lib = Path.Combine(documents, _filePath);
                var url = NSUrl.FromFilename(lib);
                return url;
            }
        }
    }


    public class PreviewControllerDS : QLPreviewControllerDataSource
    {
        private readonly QLPreviewItem _item;

        public PreviewControllerDS(QLPreviewItem item)
        {
            _item = item;
        }

        public override nint PreviewItemCount(QLPreviewController controller)
        {
            return (nint)1;
        }

        public override IQLPreviewItem GetPreviewItem(QLPreviewController controller, nint index)
        {
            return _item;
        }
    }
}
{% endhighlight %}
{% endtabs %}

### Step 5: Implement MacCatalyst Platform

Add a new partial class file named `SaveService.cs` under `Platforms/MacCatalyst/` directory to save and view Excel documents on Mac:

{% tabs %}
{% highlight c# %}
using Foundation;
using QuickLook;
using System;
using System.IO;
using System.Threading.Tasks;
using UIKit;

namespace GettingStarted
{
    public partial class SaveService
    {
        public partial void SaveAndView(string filename, string contentType, MemoryStream stream)
        {
            string path = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);
            string filePath = Path.Combine(path, filename);
            stream.Position = 0;
            //Saves the document
            using FileStream fileStream = new(filePath, FileMode.Create, FileAccess.ReadWrite);
            stream.CopyTo(fileStream);
            fileStream.Flush();
            fileStream.Dispose();
            //Launch the file
            //Added this code to resolve the warning thrown when CI compiles.
            UIViewController? currentController = UIApplication.SharedApplication.ConnectedScenes.OfType<UIWindowScene>().SelectMany(scene => scene.Windows).FirstOrDefault(window => window.IsKeyWindow)!.RootViewController;
            while (currentController!.PresentedViewController != null)
                currentController = currentController.PresentedViewController;
            UIView? currentView = currentController.View;

            QLPreviewController qlPreview = new();
            QLPreviewItem item = new QLPreviewItemBundle(filename, filePath);
            qlPreview.DataSource = new PreviewControllerDS(item);
            currentController.PresentViewController((UIViewController)qlPreview, true, null);
        }
    }
}
public class QLPreviewItemFileSystem : QLPreviewItem
{
    readonly string _fileName, _filePath;

    public QLPreviewItemFileSystem(string fileName, string filePath)
    {
        _fileName = fileName;
        _filePath = filePath;
    }

    public override string PreviewItemTitle
    {
        get
        {
            return _fileName;
        }
    }
    public override NSUrl PreviewItemUrl
    {
        get
        {
            return NSUrl.FromFilename(_filePath);
        }
    }
}

public class QLPreviewItemBundle : QLPreviewItem
{
    readonly string _fileName, _filePath;
    public QLPreviewItemBundle(string fileName, string filePath)
    {
        _fileName = fileName;
        _filePath = filePath;
    }

    public override string PreviewItemTitle
    {
        get
        {
            return _fileName;
        }
    }
    public override NSUrl PreviewItemUrl
    {
        get
        {
            var documents = NSBundle.MainBundle.BundlePath;
            var lib = Path.Combine(documents, _filePath);
            var url = NSUrl.FromFilename(lib);
            return url;
        }
    }
}

public class PreviewControllerDS : QLPreviewControllerDataSource
{
    private readonly QLPreviewItem _item;

    public PreviewControllerDS(QLPreviewItem item)
    {
        _item = item;
    }

    public override nint PreviewItemCount(QLPreviewController controller)
    {
        return (nint)1;
    }

    public override IQLPreviewItem GetPreviewItem(QLPreviewController controller, nint index)
    {
        return _item;
    }
}
{% endhighlight %}
{% endtabs %}

## Export to Excel

You can export the SfTreeGrid to an Excel worksheet by using the [TreeGridExcelExportingController](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingController.html) class. Each method returns an `ExcelEngine`, except the worksheet overload, which returns the `IWorksheet`. The controller provides the following methods:

| Method | Return type | Description |
|--------|-------------|-------------|
| `ExportToExcel(SfTreeGrid treeGrid)` | `ExcelEngine` | Exports the tree grid with the default export options. |
| `ExportToExcel(SfTreeGrid treeGrid, TreeGridExcelExportingOption exportOption)` | `ExcelEngine` | Exports the tree grid with the given export options. |
| `ExportToExcel(SfTreeGrid treeGrid, ObservableCollection<object> selectedItems, TreeGridExcelExportingOption? exportOption = null)` | `ExcelEngine` | Exports only the given selected rows, such as `SfTreeGrid.SelectedRows`. |
| `ExportToExcel(SfTreeGrid treeGrid, TreeGridView treeGridView, TreeGridExcelExportingOption exportingOption)` | `ExcelEngine` | Exports the tree grid by using the given underlying `TreeGridView`. |
| `ExportToExcel(SfTreeGrid treeGrid, TreeGridView treeGridView, TreeGridExcelExportingOption exportingOption, IWorksheet worksheet)` | `IWorksheet` | Exports the tree grid to the given worksheet and returns the worksheet. |

The following example shows a tree grid with an export button. The examples in this topic use the `EmployeeInfo` model and the `EmployeeInfoViewModel` class created in the [Getting Started](https://help.syncfusion.com/maui/treegrid/getting-started) topic.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:syncfusion="clr-namespace:Syncfusion.Maui.TreeGrid;assembly=Syncfusion.Maui.TreeGrid"
             xmlns:local="clr-namespace:GettingStarted"
             x:Class="GettingStarted.MainPage">

    <ContentPage.BindingContext>
        <local:EmployeeInfoViewModel />
    </ContentPage.BindingContext>

    <Grid RowDefinitions="Auto,*">
        <Button Text="Export to Excel" Clicked="ExportToExcel_Clicked" />
        <syncfusion:SfTreeGrid x:Name="treeGrid"
                               Grid.Row="1"
                               AutoGenerateColumnsMode="None"
                               ItemsSource="{Binding PersonDetails}"
                               ChildPropertyName="Children">
            <syncfusion:SfTreeGrid.Columns>
                <syncfusion:TreeGridTextColumn MappingName="FirstName" HeaderText="First Name" />
                <syncfusion:TreeGridTextColumn MappingName="LastName" HeaderText="Last Name" />
                <syncfusion:TreeGridTextColumn MappingName="EmpId" HeaderText="Employee ID" />
                <syncfusion:TreeGridTextColumn MappingName="Salary" HeaderText="Salary" Format="C2" />
            </syncfusion:SfTreeGrid.Columns>
        </syncfusion:SfTreeGrid>
    </Grid>
</ContentPage>
{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}
using Syncfusion.Maui.TreeGrid.Exporting;
using Syncfusion.XlsIO;

private void ExportToExcel_Clicked(object sender, EventArgs e)
{
    TreeGridExcelExportingController excelExport = new TreeGridExcelExportingController();
    ExcelEngine excelEngine = excelExport.ExportToExcel(this.treeGrid);
    IWorkbook workbook = excelEngine.Excel.Workbooks[0];

    MemoryStream stream = new MemoryStream();
    workbook.SaveAs(stream);
    workbook.Close();
    excelEngine.Dispose();

    SaveService saveService = new();
    saveService.SaveAndView("ExportFeature.xlsx", "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", stream);
}
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format" src="Images/export-to-excel/maui-treegrid-export-to-excel.png" width="689"/>

N> The returned `ExcelEngine` must be disposed after the workbook is saved, as shown in the example.

### ExportToExcel

To customize the export, pass a [TreeGridExcelExportingOption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html) as the second argument of the [ExportToExcel](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingController.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingController_ExportToExcel_Syncfusion_Maui_TreeGrid_SfTreeGrid_) method.

{% tabs %}
{% highlight c# %}
private void ExportToExcel_Clicked(object sender, EventArgs e)
{
    TreeGridExcelExportingController excelExport = new TreeGridExcelExportingController();
    TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
    ExcelEngine excelEngine = excelExport.ExportToExcel(this.treeGrid, option);
    IWorkbook workbook = excelEngine.Excel.Workbooks[0];

    MemoryStream stream = new MemoryStream();
    workbook.SaveAs(stream);
    workbook.Close();
    excelEngine.Dispose();

    SaveService saveService = new();
    saveService.SaveAndView("ExportFeature.xlsx", "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", stream);
}
{% endhighlight %}
{% endtabs %}

### Exporting to an existing worksheet

To export the SfTreeGrid into a worksheet that you have already created, pass the worksheet to the `ExportToExcel` overload that accepts an `IWorksheet`. The export starts at the [StartRowIndex](#exporting-the-tree-grid-from-a-specified-row-and-column-index) and [StartColumnIndex](#exporting-the-tree-grid-from-a-specified-row-and-column-index) of the export option, so you can place the tree grid next to your own content.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingController excelExport = new TreeGridExcelExportingController();
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.StartRowIndex = 3;

using ExcelEngine excelEngine = new ExcelEngine();
IApplication application = excelEngine.Excel;
IWorkbook workbook = application.Workbooks.Create(1);
IWorksheet worksheet = workbook.Worksheets[0];
worksheet["A1"].Text = "Employee Hierarchy";

excelExport.ExportToExcel(this.treeGrid, this.treeGrid.View, option, worksheet);

MemoryStream stream = new MemoryStream();
workbook.SaveAs(stream);
workbook.Close();

SaveService saveService = new();
saveService.SaveAndView("ExportFeature.xlsx", "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", stream);
{% endhighlight %}
{% endtabs %}

## Exporting behavior

The following points describe how the SfTreeGrid data is exported to Excel:

* **Hierarchy and node order:** All the nodes are exported in tree order, including the children of collapsed nodes. The tree grid creates the child nodes of a node only after the node is expanded, and the export creates the missing child nodes so that the complete hierarchy is available in the worksheet.
* **Outline grouping:** The hierarchy is represented by the native outline (row grouping) of Excel, so no indent columns are exported. The children of each parent node are grouped under the parent row. A group is collapsed in the worksheet when its parent node is collapsed in the SfTreeGrid. Refer to [Expand and collapse nodes in Excel](#expand-and-collapse-nodes-in-excel) for more details.
* **Columns:** Only the visible columns are exported. A column whose `Visible` property is `false` and the columns listed in `ExcludedColumns` are not exported.
* **Cell values:** The cell value is read from the data item by using the column `MappingName`, and the column `Format` is applied to the value.
* **Alignment:** The text alignment of the header and record cells follows the `HeaderTextAlignment` and `CellTextAlignment` of the column.
* **Template columns:** The Excel cell content is created from the value of the `MappingName` property. The views inside a `TreeGridTemplateColumn` are not captured in the exported worksheet.

### Supported combinations

| Feature | Behavior when exporting to Excel |
|---------|----------------------------------|
| Hierarchical data | Exported in tree order with native Excel outline grouping when `CanShowExpanderColumn` is `true`. |
| Stacked headers | Exported as merged cells when `CanExportStackedHeaders` is `true`. |
| Column format | The `Format` of the column is applied to the exported value. Refer to [Exporting formatted text and actual value](#exporting-formatted-text-and-actual-value). |
| Selection | Selected rows can be exported by passing `SfTreeGrid.SelectedRows` to `ExportToExcel`. |
| Grid style | The `DefaultStyle` of the tree grid is applied when `CanApplyGridStyle` is `true`. |
| Excel sorting and filtering | Enabled on the column header row when `CanAllowSortingAndFiltering` is `true`. |

### Known limitations

* The content of template columns is not exported.

## Exporting options

The [TreeGridExcelExportingOption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html) class provides the following properties to customize the Excel export:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| [ExcelVersion](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcelVersion) | `ExcelVersion` | `Excel2013` | Gets or sets the version of the exported workbook. |
| [StartColumnIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_StartColumnIndex) | `int` | `1` | Gets or sets the column index of the worksheet from which the export starts. |
| [StartRowIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_StartRowIndex) | `int` | `1` | Gets or sets the row index of the worksheet from which the export starts. |
| [ExportMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExportMode) | `ExportMode` | `Text` | Gets or sets whether the data is exported as text or as a value with an Excel number format. |
| [ExcludedColumns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcludedColumns) | `List<string>` | Empty list | Gets or sets the mapping names of the columns that are excluded from exporting. |
| [Columns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_Columns) | `IEnumerable<TreeGridColumn>?` | `null` | Gets the columns that are exported. It is populated during the export and does not contain the `ExcludedColumns`. |
| [Sheet](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_Sheet) | `IWorksheet?` | `null` | Gets the worksheet to which the tree grid is exported. |
| [ExcelRowIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcelRowIndex) | `int` | `1` | Gets the index of the row that is being exported. |
| [ExcelColumnIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcelColumnIndex) | `int` | `1` | Gets the index of the column that is being exported. |
| [CanExportHeader](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportHeader) | `bool` | `true` | Gets or sets whether the column header row is exported. |
| [CanExportStackedHeaders](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportStackedHeaders) | `bool` | `false` | Gets or sets whether the stacked header rows are exported. |
| [CanShowExpanderColumn](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanShowExpanderColumn) | `bool` | `true` | Gets or sets whether the hierarchy is grouped by using the native Excel outline, so the rows can be expanded and collapsed in Excel. |
| [CanAllowSortingAndFiltering](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanAllowSortingAndFiltering) | `bool` | `false` | Gets or sets whether Excel sorting and filtering is enabled on the column header row. |
| [CanApplyGridStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanApplyGridStyle) | `bool` | `false` | Gets or sets whether the style of the tree grid is applied to the exported worksheet. |
| [CanExportColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportColumnWidth) | `bool` | `true` | Gets or sets whether the column widths of the tree grid are exported. |
| [CanExportRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportRowHeight) | `bool` | `true` | Gets or sets whether the row heights of the tree grid are exported. |
| [DefaultColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_DefaultColumnWidth) | `int` | `50` | Gets or sets the column width in pixels used when the column widths are not exported. |
| [DefaultRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_DefaultRowHeight) | `int` | `50` | Gets or sets the row height in pixels used when the row heights are not exported. |
| [HeaderStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_HeaderStyle) | `TreeGridExportCellStyle?` | `null` | Gets or sets the style of the exported header cells. |
| [RecordStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_RecordStyle) | `TreeGridExportCellStyle?` | `null` | Gets or sets the style of the exported record cells. |

### Exporting formatted text and actual value

By default, the [ExportMode](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExportMode) is `ExportMode.Text`, and the formatted text of the cell is exported. To export the value with an Excel number format that is derived from the `Format` of the column, set the `ExportMode` property to `ExportMode.Value`.

| Value | Description |
|-------|-------------|
| `Text` | Exports the formatted text to Excel. This is the default value. |
| `Value` | Exports the value to Excel and sets the Excel number format based on the column format, such as currency, number, percentage, and date. |

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingController excelExport = new TreeGridExcelExportingController();
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.ExportMode = ExportMode.Value;
ExcelEngine excelEngine = excelExport.ExportToExcel(this.treeGrid, option);
IWorkbook workbook = excelEngine.Excel.Workbooks[0];
{% endhighlight %}
{% endtabs %}

### Getting RowIndex, ColumnIndex and Columns for customization

* [ExcelColumnIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcelColumnIndex) returns the index of the column that is being exported.
* [ExcelRowIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcelRowIndex) returns the index of the row that is being exported.
* [Columns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_Columns) returns the collection of the columns that are exported. The columns in the `ExcludedColumns` list and the columns that are not visible are not part of this collection.

These properties are read-only and are updated while the export is running. After the export is complete, `ExcelRowIndex` points to the row after the last exported row.

### Exclude columns when exporting

By default, all the visible columns are exported to Excel. To exclude specific columns, add their `MappingName` to the [ExcludedColumns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcludedColumns) list.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.ExcludedColumns = new List<string> { "LastName", "EmpId" };
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format with certain columns excluded" src="Images/export-to-excel/maui-treegrid-exclude-columns.png" width="689"/>

### Export header

By default, the column headers are exported to the Excel worksheet. To export the SfTreeGrid without column headers, set the [CanExportHeader](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportHeader) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanExportHeader = false;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format without header cells" src="Images/export-to-excel/maui-treegrid-exclude-header.png" width="689"/>

### Export stacked headers

By default, the stacked headers are not exported to the Excel worksheet. To export the SfTreeGrid with its [StackedHeaderRows](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_StackedHeaderRows), set the [CanExportStackedHeaders](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportStackedHeaders) property to `true`. Each stacked column is exported as a merged cell that spans its child columns. Refer to [Stacked Headers](https://help.syncfusion.com/maui/treegrid/stacked-headers) to learn how to create them.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanExportStackedHeaders = true;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format with stacked headers" src="Images/export-to-excel/maui-treegrid-stacked-headers.png" width="689"/>

### Expand and collapse nodes in Excel

By default, the exported worksheet groups the child rows of each parent row by using the native outline of Excel. The outline buttons let you expand and collapse the hierarchy in Excel. A group is collapsed when its parent node is collapsed in the SfTreeGrid. To export the nodes without the outline, set the [CanShowExpanderColumn](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanShowExpanderColumn) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanShowExpanderColumn = false;
{% endhighlight %}
{% endtabs %}

N> Because the outline is the only representation of the hierarchy in the worksheet, no indentation is exported. When `CanShowExpanderColumn` is `false`, all the nodes are exported as a flat list in tree order.

### Export Selected Rows of SfTreeGrid

The SfTreeGrid allows you to export only the selected rows by passing the [SfTreeGrid.SelectedRows](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_SelectedRows) collection to the `ExportToExcel` method. The selected rows are exported in tree order, and the optional third argument accepts the export options.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingController excelExport = new TreeGridExcelExportingController();
ObservableCollection<object> selectedItems = this.treeGrid.SelectedRows;
ExcelEngine excelEngine = excelExport.ExportToExcel(this.treeGrid, selectedItems);
{% endhighlight %}
{% endtabs %}

N> Only the rows that are visible in the tree grid can be selected. Therefore, the children of collapsed nodes are not included in the exported selection. Refer to [Selection](https://help.syncfusion.com/maui/treegrid/selection) for more details.

### Customize Exporting Excel Version

The SfTreeGrid allows you to export to a specific Excel version by using the [ExcelVersion](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_ExcelVersion) property. The default version is `Excel2013`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.ExcelVersion = Syncfusion.XlsIO.ExcelVersion.Excel2016;
{% endhighlight %}
{% endtabs %}

### Exporting the tree grid from a specified row and column index

The indexes of the worksheet are 1-based. By default, the export starts from the first row and the first column.

#### StartColumnIndex

Use the [StartColumnIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_StartColumnIndex) property to specify the column from which the export starts.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.StartColumnIndex = 3;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format from the specified column index" src="Images/export-to-excel/maui-treegrid-start-column-index.png" width="689"/>

#### StartRowIndex

Use the [StartRowIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_StartRowIndex) property to specify the row from which the export starts.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.StartRowIndex = 3;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format from the specified row index" src="Images/export-to-excel/maui-treegrid-start-row-index.png" width="689"/>

### Exporting with sorting and filtering

The SfTreeGrid allows you to enable the sorting and filtering drop-downs of Excel on the column header row of the exported worksheet by setting the [CanAllowSortingAndFiltering](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanAllowSortingAndFiltering) property to `true`. By default, this property is `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanAllowSortingAndFiltering = true;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel with sorting and filtering enabled" src="Images/export-to-excel/maui-treegrid-sorting-and-filtering.png" width="689"/>

### Applying styles while exporting

To apply the default style of the SfTreeGrid to the exported worksheet, set the [CanApplyGridStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanApplyGridStyle) property to `true`. The grid line color, and the background and text colors of the header, stacked header, and record rows are taken from [SfTreeGrid.DefaultStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_DefaultStyle). By default, the data is exported without the style of the tree grid.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanApplyGridStyle = true;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel with the grid style applied" src="Images/export-to-excel/maui-treegrid-apply-grid-style.png" width="689"/>

The cell styles are defined by the [TreeGridExportCellStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExportCellStyle.html) class, which has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `BackgroundColor` | `Color?` | Gets or sets the background color of the exported cell. |
| `TextColor` | `Color?` | Gets or sets the text color of the exported cell. |
| `BorderColor` | `Color?` | Gets or sets the border color of the exported cell. When it is set, a thin border is applied. |
| `FontInfo` | `TreeGridExportFontInfo?` | Gets or sets the font information of the exported cell. |

The class has a parameterless constructor and a constructor that accepts the background and text colors. The [TreeGridExportFontInfo](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExportFontInfo.html) class has the following properties:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Bold` | `bool` | `false` | Gets or sets whether the text is bold. |
| `Italic` | `bool` | `false` | Gets or sets whether the text is italic. |
| `Size` | `double` | `11` | Gets or sets the font size. |
| `Underline` | `ExcelUnderline` | `None` | Gets or sets the underline style. |
| `FontName` | `string` | `Calibri` | Gets or sets the font name. |

You can customize the following styles when exporting to Excel:

* `HeaderStyle`: The column header cells.
* `RecordStyle`: The data record cells.

#### HeaderStyle

The SfTreeGrid allows you to export the column headers with a custom style by using the [HeaderStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_HeaderStyle) property.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.HeaderStyle = new TreeGridExportCellStyle()
{
    BackgroundColor = Color.FromArgb("#0074E3"),
    BorderColor = Colors.DarkBlue,
    TextColor = Colors.White,
    FontInfo = new TreeGridExportFontInfo()
    {
        Bold = true,
    }
};
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format with a custom style applied for header cells" src="Images/export-to-excel/maui-treegrid-header-style.png" width="689"/>

#### RecordStyle

The SfTreeGrid allows you to export the records with a custom style by using the [RecordStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_RecordStyle) property.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.RecordStyle = new TreeGridExportCellStyle()
{
    BackgroundColor = Color.FromArgb("#AFD5FB"),
    BorderColor = Colors.DarkBlue,
    TextColor = Colors.Black,
    FontInfo = new TreeGridExportFontInfo()
    {
        Italic = true,
    }
};
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format with a custom style applied for record cells" src="Images/export-to-excel/maui-treegrid-record-style.png" width="689"/>

N> When `HeaderStyle` is set, the style of the tree grid is not applied to the header, even when `CanApplyGridStyle` is `true`. The `RecordStyle` is applied to every record row.

## Row Height and Column Width customization

### ExportColumnWidth

By default, the columns are exported with the actual column widths of the SfTreeGrid. To export all the columns with the [DefaultColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_DefaultColumnWidth) value, set the [CanExportColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportColumnWidth) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanExportColumnWidth = false;
{% endhighlight %}
{% endtabs %}

### ExportRowHeight

By default, the rows are exported with the actual row heights of the SfTreeGrid. To export all the rows with the [DefaultRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_DefaultRowHeight) value, set the [CanExportRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridExcelExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridExcelExportingOption_CanExportRowHeight) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.CanExportRowHeight = false;
{% endhighlight %}
{% endtabs %}

### DefaultColumnWidth

The `DefaultColumnWidth` value, in pixels, is applied to all the columns of the Excel worksheet when `CanExportColumnWidth` is `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.DefaultColumnWidth = 150;
option.CanExportColumnWidth = false;
{% endhighlight %}
{% endtabs %}

### DefaultRowHeight

The `DefaultRowHeight` value, in pixels, is applied to all the rows of the Excel worksheet when `CanExportRowHeight` is `false`.

{% tabs %}
{% highlight c# %}
TreeGridExcelExportingOption option = new TreeGridExcelExportingOption();
option.DefaultRowHeight = 80;
option.CanExportRowHeight = false;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to Excel format with a custom default row height" src="Images/export-to-excel/maui-treegrid-default-row-height.png" width="689"/>

## Events

The SfTreeGrid provides the following events during the Excel export process. These events are raised on the `TreeGridExcelExportingController` instance, and the `sender` is the `SfTreeGrid`.

| Event | Event arguments | Description |
|-------|-----------------|-------------|
| `RowExporting` | `TreeGridRowExcelExportingEventArgs` | Raised when a record row is being exported. Use it to customize the style of the row range or the worksheet. |
| `CellExporting` | `TreeGridCellExcelExportingEventArgs` | Raised when a header, stacked header, or record cell is being exported. Use it to customize the cell style or value. |

### RowExporting

The `RowExporting` event is raised for each record row with [TreeGridRowExcelExportingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridRowExcelExportingEventArgs.html), which contains the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `Range` | `IRange` | Gets the Excel range of the row being exported. It provides full access to the cells of the row. |
| `Worksheet` | `IWorksheet` | Gets the worksheet being exported. Use it to set worksheet properties such as sheet protection and gridlines. |
| `RowType` | `ExportRowType` | Gets the type of the row. The event is raised for the `RecordRow` type. |
| `Node` | `TreeNode?` | Gets the tree node of the row being exported. |

The class also has a public constructor that accepts a row range, a worksheet, and a row type, and a constructor that additionally accepts a `TreeNode`.

The following example changes the background color of the rows based on the level of the node:

{% tabs %}
{% highlight c# %}
excelExport.RowExporting += ExcelExport_RowExporting;

private void ExcelExport_RowExporting(object? sender, TreeGridRowExcelExportingEventArgs e)
{
    if (e.RowType == ExportRowType.RecordRow && e.Node?.Level == 0)
    {
        e.Range.CellStyle.ColorIndex = Syncfusion.XlsIO.ExcelKnownColors.Aqua;
    }
}
{% endhighlight %}
{% endtabs %}

### CellExporting

The `CellExporting` event is raised for each header cell, stacked header cell, and record cell with [TreeGridCellExcelExportingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridCellExcelExportingEventArgs.html), which contains the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `CellType` | `ExportCellType` | Gets the type of the cell, such as `HeaderCell`, `RecordCell`, or `StackedHeaderCell`. Use it to apply different styles based on the cell type. |
| `CellValue` | `object` | Gets or sets the value of the exported cell. Change it to export a different value. |
| `ColumnName` | `string` | Gets the `MappingName` of the column of the cell. Use it to customize specific columns. |
| `Handled` | `bool` | Gets or sets whether the cell export is handled. When it is `true` for a record cell, the `CellValue` is not written to the worksheet, so you can write the cell content yourself by using `Range`. |
| `Range` | `IRange` | Gets the Excel range of the cell being exported. It provides full access to the cell in Excel. |
| `Node` | `TreeNode?` | Gets the tree node of the cell. It is `null` for header and stacked header cells. |
| `Level` | `int` | Gets the level of the node. It is `0` for root nodes, `1` for first-level child nodes, and so on. It is `0` for header and stacked header cells. |

The following example customizes the cell style based on the column name:

{% tabs %}
{% highlight c# %}
excelExport.CellExporting += ExcelExport_CellExporting;

private void ExcelExport_CellExporting(object? sender, TreeGridCellExcelExportingEventArgs e)
{
    if (e.CellType == ExportCellType.RecordCell && e.ColumnName == "Salary")
    {
        e.Range.CellStyle.Font.Color = Syncfusion.XlsIO.ExcelKnownColors.Red;
    }
}
{% endhighlight %}
{% endtabs %}

#### Customize cells based on node level

Use the `Level` or `Node` property to customize the cells based on the position of the node in the hierarchy:

{% tabs %}
{% highlight c# %}
private void ExcelExport_CellExporting(object? sender, TreeGridCellExcelExportingEventArgs e)
{
    if (e.CellType == ExportCellType.RecordCell && e.Level == 0)
    {
        e.Range.CellStyle.Font.Bold = true;
    }
}
{% endhighlight %}
{% endtabs %}

## Public types

The following table lists the public types that are used for the Excel export in the `Syncfusion.Maui.TreeGrid.Exporting` namespace:

| Type | Kind | Description |
|------|------|-------------|
| `TreeGridExcelExportingController` | Class | Exports the SfTreeGrid to an Excel worksheet and provides the export events. |
| `TreeGridExcelExportingOption` | Class | Provides the options to customize the Excel export. |
| `TreeGridRowExcelExportingEventArgs` | Class | Provides data for the `RowExporting` event. |
| `TreeGridCellExcelExportingEventArgs` | Class | Provides data for the `CellExporting` event. |
| `TreeGridExportCellStyle` | Class | Defines the background, text, border, and font of an exported cell. |
| `TreeGridExportFontInfo` | Class | Defines the font settings of an exported cell. |
| `ExportCellType` | Enum | Specifies the type of the exported cell: `HeaderCell`, `RecordCell`, `IndentCell`, or `StackedHeaderCell`. |
| `ExportRowType` | Enum | Specifies the type of the exported row: `RecordRow`, `StackedHeaderRow`, or `HeaderRow`. |
| `ExportMode` | Enum | Specifies whether the data is exported as `Text` or `Value`. |

## See also

* [Export to PDF in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/export-to-pdf)
* [Stacked Headers in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/stacked-headers)
* [Selection in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/selection)
* [Styling in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/styling)
