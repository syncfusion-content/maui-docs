---
layout: post
title: Export to PDF in .NET MAUI Tree Grid | Syncfusion®
description: Learn how to export data from Syncfusion® .NET MAUI Tree Grid to PDF, including hierarchical indentation, styling, headers, footers, and events.
platform: MAUI
control: SfTreeGrid
documentation: ug
appliesto: UI Component Suite
keywords : maui tree grid, maui treegrid, maui grid, grid maui, .net maui treegrid, .net maui tree grid, .net maui export to pdf, maui treegrid export to pdf, treegrid pdf export
---

# Export to PDF in .NET MAUI Tree Grid

The [.NET MAUI Tree Grid](https://www.syncfusion.com/maui-controls/maui-treegrid) ([SfTreeGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html)) supports exporting its hierarchical data to a PDF document. The exported PDF keeps the tree order of the nodes and indents each node according to its level. You can customize the exported document by excluding columns, changing the cell and header styles, adding page headers and footers, controlling row heights and column widths, and handling the export events.

To export the SfTreeGrid to a PDF file, install the following NuGet package:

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

Create a platform-agnostic SaveService class in your portable project with partial methods that will be implemented for each platform (Windows, Android, iOS, MacCatalyst). This helper class handles saving and viewing PDF files across all platforms.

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

Add a new partial class file named `SaveService.cs` under `Platforms/Windows/` directory to save and view PDF documents on Windows:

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
                if (extension == ".pdf")
                {
                    savePicker.DefaultFileExtension = ".pdf";
                    savePicker.SuggestedFileName = filename;
 
                    //Saves the file as Pdf file.
                    savePicker.FileTypeChoices.Add("PDF", new List<string>() { ".pdf" });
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

Add a new partial class file named `SaveService.cs` under `Platforms/Android/` directory to save and view PDF documents on Android:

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

Create a new XML file named `file_paths.xml` under **Resources → xml** folder of the Android project and add the following code:

{% tabs %}
{% highlight XAML %}
<?xml version="1.0" encoding="UTF-8" ?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
   <external-path name="external_files" path="."/>
</paths>
{% endhighlight %}
{% endtabs %}

Add the following code to the `AndroidManifest.xml` file located under **Properties** folder:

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

Add a new partial class file named `SaveService.cs` under `Platforms/iOS/` directory to save and view PDF documents on iOS:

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

Add a new partial class file named `SaveService.cs` under `Platforms/MacCatalyst/` directory to save and view PDF documents on Mac:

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

## Export to PDF

You can export the SfTreeGrid to a PDF document by using the [TreeGridPdfExportingController](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingController.html) class. The controller provides the following methods:

| Method | Return type | Description |
|--------|-------------|-------------|
| `ExportToPdf(SfTreeGrid treeGrid)` | `PdfDocument` | Exports the tree grid with the default export options. |
| `ExportToPdf(SfTreeGrid treeGrid, TreeGridPdfExportingOption exportOption)` | `PdfDocument` | Exports the tree grid with the given export options. |
| `ExportToPdf(SfTreeGrid treeGrid, ObservableCollection<object> selectedItems, TreeGridPdfExportingOption? exportOption = null)` | `PdfDocument` | Exports only the given selected rows, such as `SfTreeGrid.SelectedRows`. |
| `ExportToPdf(SfTreeGrid treeGrid, TreeGridView? treeGridView, TreeGridPdfExportingOption exportOption)` | `PdfDocument` | Exports the tree grid by using the given underlying `TreeGridView`. |
| `ExportToPdfGrid(SfTreeGrid treeGrid, TreeGridView? treeGridView, TreeGridPdfExportingOption exportOption, PdfDocument? pdfDocument = null)` | `PdfGrid?` | Creates a `PdfGrid` equivalent to the tree grid, which you can draw on any page of a PDF document. Returns `null` when there are no columns to export. |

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
        <Button Text="Export to PDF" Clicked="ExportToPDF_Clicked" />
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
using Syncfusion.Pdf;

private void ExportToPDF_Clicked(object sender, EventArgs e)
{
    TreeGridPdfExportingController pdfExport = new TreeGridPdfExportingController();
    PdfDocument pdfDoc = pdfExport.ExportToPdf(this.treeGrid);

    MemoryStream stream = new MemoryStream();
    pdfDoc.Save(stream);
    pdfDoc.Close(true);

    SaveService saveService = new();
    saveService.SaveAndView("ExportFeature.pdf", "application/pdf", stream);
}
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format" src="Images/export-to-pdf/maui-treegrid-export-to-pdf.png" width="689"/>

### ExportToPdf

Use the [ExportToPdf](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingController.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingController_ExportToPdf_Syncfusion_Maui_TreeGrid_SfTreeGrid_) method to create a `PdfDocument` from the tree grid. To customize the export, pass a [TreeGridPdfExportingOption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html) as the second argument.

{% tabs %}
{% highlight c# %}
private void ExportToPDF_Clicked(object sender, EventArgs e)
{
    TreeGridPdfExportingController pdfExport = new TreeGridPdfExportingController();
    TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
    PdfDocument pdfDoc = pdfExport.ExportToPdf(this.treeGrid, option);

    MemoryStream stream = new MemoryStream();
    pdfDoc.Save(stream);
    pdfDoc.Close(true);

    SaveService saveService = new();
    saveService.SaveAndView("ExportFeature.pdf", "application/pdf", stream);
}
{% endhighlight %}
{% endtabs %}

### ExportToPdfGrid

Alternatively, use the [ExportToPdfGrid](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingController.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingController_ExportToPdfGrid_Syncfusion_Maui_TreeGrid_SfTreeGrid_Syncfusion_Maui_TreeGrid_TreeGridView_Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_Syncfusion_Pdf_PdfDocument_) method to get the exported `PdfGrid`. This is useful when you want to draw the tree grid on a specific page and position along with your own content.

{% tabs %}
{% highlight c# %}
private void ExportToPDF_Clicked(object sender, EventArgs e)
{
    TreeGridPdfExportingController pdfExport = new TreeGridPdfExportingController();
    PdfDocument pdfDoc = new PdfDocument();
    PdfPage page = pdfDoc.Pages.Add();

    PdfGrid? pdfGrid = pdfExport.ExportToPdfGrid(this.treeGrid, this.treeGrid.View, new TreeGridPdfExportingOption()
    {
        CanFitAllColumnsInOnePage = true
    }, pdfDoc);

    pdfGrid?.Draw(page, new Syncfusion.Drawing.PointF(10, 10));

    MemoryStream stream = new MemoryStream();
    pdfDoc.Save(stream);
    pdfDoc.Close(true);

    SaveService saveService = new();
    saveService.SaveAndView("ExportFeature.pdf", "application/pdf", stream);
}
{% endhighlight %}
{% endtabs %}

N> `ExportToPdfGrid` requires the `Syncfusion.Pdf.Grid` namespace. Because this method only creates the `PdfGrid`, the `HeaderAndFooterExporting` event is not raised. Use `ExportToPdf` when you need the page header and footer.

## Exporting behavior

The following points describe how the SfTreeGrid data is exported to PDF:

* **Hierarchy and node order:** Nodes are exported in tree order. Only the nodes that are currently visible are exported, which means the children of a collapsed node are not exported. Expand the nodes in the tree grid before exporting to include their children.
* **Indentation:** By default, each node is indented according to its level in the hierarchy. The indentation is created with additional narrow columns, one for each level of the deepest visible node. You can turn off the indentation or change the width of the indent columns. Refer to [Indentation](#indentation) for more details.
* **Columns:** Only the visible columns are exported. A column whose `Visible` property is `false` and the columns listed in `ExcludedColumns` are not exported.
* **Cell values:** The cell value is read from the data item by using the column `MappingName`, and the column `Format` is applied to the value.
* **Alignment:** The text alignment of the header and record cells follows the `HeaderTextAlignment` and `CellTextAlignment` of the column.
* **Template columns:** The PDF cell content is created from the value of the `MappingName` property. The views inside a `TreeGridTemplateColumn` are not captured in the exported document.

### Supported combinations

| Feature | Behavior when exporting to PDF |
|---------|--------------------------------|
| Hierarchical data | Exported in tree order with indentation. Only expanded nodes are exported. |
| Stacked headers | Exported when `CanExportStackedHeaders` is `true`. |
| Column format | The `Format` of the column is applied to the exported value. |
| Selection | Selected rows can be exported by passing `SfTreeGrid.SelectedRows` to `ExportToPdf`. |
| Grid style | The `DefaultStyle` of the tree grid is applied when `CanApplyGridStyle` is `true`. |

### Known limitations

* The collapsed child nodes are not exported to PDF. This differs from [Export to Excel](https://help.syncfusion.com/maui/treegrid/export-to-excel), where all the nodes are exported and can be collapsed or expanded in the worksheet.
* The content of template columns is not exported.

## Exporting options

The [TreeGridPdfExportingOption](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html) class provides the following properties to customize the PDF export:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| [PdfDocument](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_PdfDocument) | `PdfDocument?` | `null` | Gets or sets the PDF document to which the tree grid is exported. When it is `null`, a new document is created. |
| [Columns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_Columns) | `IEnumerable<TreeGridColumn>?` | `null` | Gets the columns that are exported. It is populated during the export and does not contain the `ExcludedColumns`. |
| [ExcludedColumns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_ExcludedColumns) | `List<string>` | Empty list | Gets or sets the mapping names of the columns that are excluded from exporting. |
| [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_GridLineType) | `GridLineType` | `Both` | Gets or sets the type of grid lines exported to the PDF. |
| [CanFitAllColumnsInOnePage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanFitAllColumnsInOnePage) | `bool` | `false` | Gets or sets whether all the columns are fit in the width of one page. |
| [CanApplyGridStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanApplyGridStyle) | `bool` | `false` | Gets or sets whether the style of the tree grid is applied to the exported PDF. |
| [CanExportHeader](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportHeader) | `bool` | `true` | Gets or sets whether the column header row is exported. |
| [CanRepeatHeaders](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanRepeatHeaders) | `bool` | `true` | Gets or sets whether the header rows are repeated on each page. |
| [CanExportStackedHeaders](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportStackedHeaders) | `bool` | `false` | Gets or sets whether the stacked header rows are exported. |
| [CanExportColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportColumnWidth) | `bool` | `true` | Gets or sets whether the column widths of the tree grid are exported. |
| [CanExportRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportRowHeight) | `bool` | `true` | Gets or sets whether the row heights of the tree grid are exported. |
| [CanAutoFitRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanAutoFitRowHeight) | `bool` | `false` | Gets or sets whether the row height is fit automatically based on the content. |
| [CanExportIndent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportIndent) | `bool` | `true` | Gets or sets whether the hierarchical indentation is exported. |
| [IndentColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_IndentColumnWidth) | `double` | `30` | Gets or sets the width of each indent column. |
| [DefaultColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_DefaultColumnWidth) | `float` | `50` | Gets or sets the column width used when the column widths are not exported. |
| [DefaultRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_DefaultRowHeight) | `float` | `50` | Gets or sets the row height used when the row heights are not exported. |
| [StartPageIndex](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_StartPageIndex) | `int` | `0` | Gets or sets the index of the page on which the export starts. |
| [StartPoint](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_StartPoint) | `Syncfusion.Drawing.PointF` | `(0, 0)` | Gets or sets the position on the start page from which the export starts. |
| [HeaderStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_HeaderStyle) | `PdfGridCellStyle?` | `null` | Gets or sets the style of the exported header cells. |
| [RecordStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_RecordStyle) | `PdfGridCellStyle?` | `null` | Gets or sets the style of the exported record cells. |

### Exclude columns when exporting

By default, all the visible columns are exported to PDF. To exclude specific columns, add their `MappingName` to the [ExcludedColumns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_ExcludedColumns) list.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.ExcludedColumns = new List<string> { "LastName", "EmpId" };
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format with certain columns excluded" src="Images/export-to-pdf/maui-treegrid-exclude-columns.png" width="689"/>

### Obtaining a PDF document

The [PdfDocument](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_PdfDocument) property enables you to export the SfTreeGrid to an existing PDF document instead of a new one.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
PdfDocument pdfDocument = new PdfDocument();
pdfDocument.Pages.Add();
pdfDocument.Pages.Add();
option.StartPageIndex = 1;
option.PdfDocument = pdfDocument;
{% endhighlight %}
{% endtabs %}

### Obtaining columns for customization

The [Columns](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_Columns) property returns the collection of columns that are exported. The columns listed in `ExcludedColumns` and the columns that are not visible are not part of this collection. The property is read-only and is populated while the export is running, so you can read it in the export events.

### Column header on each page

By default, the header rows (column headers and stacked headers) are repeated on every page of the exported PDF. To show the header only on the first page, set the [CanRepeatHeaders](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanRepeatHeaders) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanRepeatHeaders = false;
{% endhighlight %}
{% endtabs %}

### Exclude column headers when exporting

By default, the column headers are exported to the PDF document. To export the SfTreeGrid without column headers, set the [CanExportHeader](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportHeader) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanExportHeader = false;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format without column header cells" src="Images/export-to-pdf/maui-treegrid-exclude-header.png" width="689"/>

### Export stacked headers

By default, the stacked headers are not exported to the PDF document. To export the SfTreeGrid with its [StackedHeaderRows](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_StackedHeaderRows), set the [CanExportStackedHeaders](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportStackedHeaders) property to `true`. Refer to [Stacked Headers](https://help.syncfusion.com/maui/treegrid/stacked-headers) to learn how to create them.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanExportStackedHeaders = true;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format with stacked headers" src="Images/export-to-pdf/maui-treegrid-stacked-headers.png" width="689"/>

### Exporting the selected rows of SfTreeGrid

The SfTreeGrid allows you to export only the selected rows. Pass the [SfTreeGrid.SelectedRows](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_SelectedRows) collection to the `ExportToPdf` method. The selected rows are exported in tree order, and the optional third argument accepts the export options.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingController pdfExport = new TreeGridPdfExportingController();
ObservableCollection<object> selectedItems = this.treeGrid.SelectedRows;
PdfDocument pdfDoc = pdfExport.ExportToPdf(this.treeGrid, selectedItems);
{% endhighlight %}
{% endtabs %}

N> Only the rows that are visible in the tree grid can be selected. Therefore, the children of collapsed nodes are not included in the exported selection. Refer to [Selection](https://help.syncfusion.com/maui/treegrid/selection) for more details.

### Export all columns on one page

By default, the columns that do not fit in the page width overflow to the next page. To scale all the columns to fit the width of a single page, set the [CanFitAllColumnsInOnePage](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanFitAllColumnsInOnePage) property to `true`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanFitAllColumnsInOnePage = true;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format with all columns fit in one page" src="Images/export-to-pdf/maui-treegrid-fit-all-columns-in-one-page.png" width="689"/>

### Exporting from a specific page and position

The SfTreeGrid allows you to start the export from a specific page and position by using the following properties:

* **StartPageIndex:** Starts exporting on the page at the specified index. If the document has fewer pages, pages are added until the start page exists.
* **StartPoint:** Starts exporting at the specified x and y coordinates of the start page.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.StartPageIndex = 2;
option.StartPoint = new Syncfusion.Drawing.PointF(0, 100);
{% endhighlight %}
{% endtabs %}

### Indentation

The SfTreeGrid exports the hierarchy by indenting each node according to its level. By default, [CanExportIndent](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportIndent) is `true`. The width of each indent column is defined by the [IndentColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_IndentColumnWidth) property, which is `30` by default.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanExportIndent = true;
option.IndentColumnWidth = 20;
{% endhighlight %}
{% endtabs %}

To export all the nodes at the same level without indentation, set `CanExportIndent` to `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanExportIndent = false;
{% endhighlight %}
{% endtabs %}

### Applying styles while exporting

To apply the default style of the SfTreeGrid to the exported PDF, set the [CanApplyGridStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanApplyGridStyle) property to `true`. The grid line color, and the background and text colors of the header, stacked header, and record rows are taken from [SfTreeGrid.DefaultStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.SfTreeGrid.html#Syncfusion_Maui_TreeGrid_SfTreeGrid_DefaultStyle). By default, the data is exported without the style of the tree grid.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanApplyGridStyle = true;
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format with the grid style applied" src="Images/export-to-pdf/maui-treegrid-export-with-default-style.png" width="689"/>

You can customize the following styles when exporting to PDF:

* `HeaderStyle`: The column header cells.
* `RecordStyle`: The data record cells.

#### HeaderStyle

The SfTreeGrid allows you to export the column headers with a custom style by using the [HeaderStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_HeaderStyle) property.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.HeaderStyle = new PdfGridCellStyle()
{
    BackgroundBrush = PdfBrushes.Gray,
    TextBrush = PdfBrushes.White,
    Font = new PdfStandardFont(PdfFontFamily.Helvetica, 10f, PdfFontStyle.Bold),
    StringFormat = new PdfStringFormat() { Alignment = PdfTextAlignment.Right, CharacterSpacing = 3f, WordSpacing = 10f }
};
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format with a custom style applied for header cells" src="Images/export-to-pdf/maui-treegrid-header-style.png" width="689"/>

#### RecordStyle

The SfTreeGrid allows you to export the records with a custom style by using the [RecordStyle](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_RecordStyle) property.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.RecordStyle = new PdfGridCellStyle()
{
    BackgroundBrush = PdfBrushes.LightBlue,
    Borders = new PdfBorders() { Bottom = PdfPens.Aqua, Left = PdfPens.AliceBlue, Right = PdfPens.Red, Top = PdfPens.RoyalBlue },
    CellPadding = new PdfPaddings(2, 2, 2, 2),
    TextBrush = PdfBrushes.Black,
    TextPen = PdfPens.Green,
    StringFormat = new PdfStringFormat() { Alignment = PdfTextAlignment.Left, CharacterSpacing = 3f, WordSpacing = 10f }
};
{% endhighlight %}
{% endtabs %}

N> When `RecordStyle` is set, the style of the tree grid is not applied to the record rows. When `CanApplyGridStyle` is `true`, the grid line color, background color, and text color of the tree grid are applied to the header cells on top of the `HeaderStyle`.

### Customizing borders

The SfTreeGrid allows you to customize the borders of the exported grid by using the [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_GridLineType) property. The property accepts the following [GridLineType](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.GridLineType.html) values:

| Value | Description |
|-------|-------------|
| `Both` | Exports both the horizontal and vertical grid lines. This is the default value. |
| `Horizontal` | Exports only the horizontal grid lines. |
| `Vertical` | Exports only the vertical grid lines. |
| `None` | Does not export any grid lines. |

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.GridLineType = GridLineType.Horizontal;
{% endhighlight %}
{% endtabs %}

The following image shows the exported PDF when `GridLineType` is set to `Horizontal`:

<img alt="Export TreeGrid to PDF format with horizontal borders only" src="Images/export-to-pdf/maui-treegrid-gridlinetype-horizontal.png" width="689"/>

The following image shows the exported PDF when `GridLineType` is set to `Vertical`:

<img alt="Export TreeGrid to PDF format with vertical borders only" src="Images/export-to-pdf/maui-treegrid-gridlinetype-vertical.png" width="689"/>

The following image shows the exported PDF when `GridLineType` is set to `None`:

<img alt="Export TreeGrid to PDF format without borders" src="Images/export-to-pdf/maui-treegrid-gridlinetype-none.png" width="689"/>

## Row height and column width customization

### ExportColumnWidth

By default, the columns are exported with the actual column widths of the SfTreeGrid. To export all the columns with the [DefaultColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_DefaultColumnWidth) value, set the [CanExportColumnWidth](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportColumnWidth) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanExportColumnWidth = false;
{% endhighlight %}
{% endtabs %}

### ExportRowHeight

By default, the rows are exported with the actual row heights of the SfTreeGrid. To export all the rows with the [DefaultRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_DefaultRowHeight) value, set the [CanExportRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanExportRowHeight) property to `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanExportRowHeight = false;
{% endhighlight %}
{% endtabs %}

### DefaultColumnWidth

The `DefaultColumnWidth` value is applied to all the data columns of the exported PDF when `CanExportColumnWidth` is `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.DefaultColumnWidth = 150;
option.CanExportColumnWidth = false;
{% endhighlight %}
{% endtabs %}

N> When `CanExportColumnWidth` is `false` and `CanFitAllColumnsInOnePage` is `true`, the data columns share the remaining page width equally instead of using `DefaultColumnWidth`.

### DefaultRowHeight

The `DefaultRowHeight` value is applied to all the rows of the exported PDF when `CanExportRowHeight` is `false`.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.DefaultRowHeight = 80;
option.CanExportRowHeight = false;
{% endhighlight %}
{% endtabs %}

### AutoFitRowHeight

To size each row based on its content instead of a fixed height, set the [CanAutoFitRowHeight](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingOption.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingOption_CanAutoFitRowHeight) property to `true`. In this case, `CanExportRowHeight` and `DefaultRowHeight` are not used.

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.CanAutoFitRowHeight = true;
{% endhighlight %}
{% endtabs %}

## Change PDF page orientation

The default page orientation of the exported PDF is portrait. To change it, create a `PdfDocument`, set its `PageSettings.Orientation`, and assign it to the `PdfDocument` property of the export option.

{% tabs %}
{% highlight c# %}
PdfDocument pdfDoc = new PdfDocument();
pdfDoc.PageSettings.Orientation = PdfPageOrientation.Landscape;

TreeGridPdfExportingOption option = new TreeGridPdfExportingOption();
option.PdfDocument = pdfDoc;

TreeGridPdfExportingController pdfExport = new TreeGridPdfExportingController();
pdfDoc = pdfExport.ExportToPdf(this.treeGrid, option);
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format in landscape orientation" src="Images/export-to-pdf/maui-treegrid-landscape-orientation.png" width="689"/>

## Setting header and footer

The SfTreeGrid allows you to add content at the top (header) or bottom (footer) of each page by handling the [HeaderAndFooterExporting](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfExportingController.html#Syncfusion_Maui_TreeGrid_Exporting_TreeGridPdfExportingController_HeaderAndFooterExporting) event. The event is raised once before the grid is drawn, with [TreeGridPdfHeaderFooterEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridPdfHeaderFooterEventArgs.html).

| Property | Type | Description |
|----------|------|-------------|
| `PdfPage` | `PdfPage` | Gets the PDF page on which the export starts. Use it to read the client size of the page. This member is a read-only field. |
| `PdfDocumentTemplate` | `PdfDocumentTemplate` | Gets the template of the exported PDF document. Assign a `PdfPageTemplateElement` to the `Top` or `Bottom` property to set the header or footer of every page. |

{% tabs %}
{% highlight c# %}
TreeGridPdfExportingController pdfExport = new TreeGridPdfExportingController();
pdfExport.HeaderAndFooterExporting += PdfExport_HeaderAndFooterExporting;

private void PdfExport_HeaderAndFooterExporting(object? sender, TreeGridPdfHeaderFooterEventArgs e)
{
    PdfFont font = new PdfStandardFont(PdfFontFamily.TimesRoman, 20f, PdfFontStyle.Bold);
    float width = e.PdfPage.GetClientSize().Width;

    PdfPageTemplateElement header = new PdfPageTemplateElement(width, 38);
    header.Graphics.DrawString("Employee Details", font, PdfBrushes.Black, 70, 3);
    e.PdfDocumentTemplate.Top = header;

    PdfPageTemplateElement footer = new PdfPageTemplateElement(width, 38);
    footer.Graphics.DrawString("Employee Details", font, PdfBrushes.Black, 70, 3);
    e.PdfDocumentTemplate.Bottom = footer;
}
{% endhighlight %}
{% endtabs %}

<img alt="Export TreeGrid to PDF format with header text" src="Images/export-to-pdf/maui-treegrid-header-and-footer.png" width="689"/>

## Events

The SfTreeGrid provides the following events during the PDF export process. These events are raised on the `TreeGridPdfExportingController` instance, and the `sender` is the `SfTreeGrid` (the `HeaderAndFooterExporting` event sender is the `PdfDocument`).

| Event | Event arguments | Description |
|-------|-----------------|-------------|
| `RowExporting` | `TreeGridRowPdfExportingEventArgs` | Raised when a record row is being exported. Use it to customize the row style. |
| `CellExporting` | `TreeGridCellPdfExportingEventArgs` | Raised when a header, stacked header, or record cell is being exported. Use it to customize the cell style or value. |
| `HeaderAndFooterExporting` | `TreeGridPdfHeaderFooterEventArgs` | Raised before the grid is drawn so that you can set the page header and footer. |

### RowExporting

The `RowExporting` event is raised for each record row with [TreeGridRowPdfExportingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridRowPdfExportingEventArgs.html), which contains the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `PdfRow` | `PdfGridRow` | Gets the PDF row being exported. Use it to customize the properties of the row, such as `Style`. |
| `PdfGrid` | `PdfGrid` | Gets the PDF grid being exported. |
| `Node` | `TreeNode?` | Gets the tree node of the row being exported. |
| `Record` | `RecordEntry?` | Gets the record of the row. `Record.Data` is the underlying data item and `Record.Level` is the level of the node. |
| `RowType` | `ExportRowType` | Gets the type of the row. The event is raised for the `RecordRow` type. |

The following example changes the background color of the rows based on the level of the node:

{% tabs %}
{% highlight c# %}
pdfExport.RowExporting += PdfExport_RowExporting;

private void PdfExport_RowExporting(object? sender, TreeGridRowPdfExportingEventArgs e)
{
    if (e.RowType == ExportRowType.RecordRow)
    {
        if (e.Node?.Level == 0)
            e.PdfRow.Style.BackgroundBrush = PdfBrushes.LightGreen;
        else
            e.PdfRow.Style.BackgroundBrush = PdfBrushes.White;
    }
}
{% endhighlight %}
{% endtabs %}

<img alt="Customize rows while exporting TreeGrid to PDF" src="Images/export-to-pdf/maui-treegrid-row-exporting-event.png" width="689"/>

N> The row style object is shared by all the rows when `RecordStyle` is assigned. Assign the background brush for every branch of the condition, as shown in the previous example, so that the style of one row is not carried over to the next row.

### CellExporting

The `CellExporting` event is raised for each header cell, stacked header cell, and record cell with [TreeGridCellPdfExportingEventArgs](https://help.syncfusion.com/cr/maui/Syncfusion.Maui.TreeGrid.Exporting.TreeGridCellPdfExportingEventArgs.html), which contains the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `CellType` | `ExportCellType` | Gets the type of the cell, such as `HeaderCell`, `RecordCell`, or `StackedHeaderCell`. Use it to apply different styles based on the cell type. |
| `CellValue` | `object` | Gets or sets the value of the exported cell. Change it to export a different value. |
| `ColumnName` | `string` | Gets the `MappingName` of the column of the cell. Use it to customize specific columns. |
| `Handled` | `bool` | Gets or sets whether the cell export is handled. When it is `true`, the `CellValue` is not written to the PDF cell. |
| `PdfGridCell` | `PdfGridCell` | Gets the PDF cell being exported. Use it to customize properties such as `Style` and `StringFormat`. |
| `Node` | `TreeNode?` | Gets the tree node of the cell. It is `null` for header and stacked header cells. |
| `Level` | `int` | Gets the level of the node. It is `0` for root nodes, `1` for first-level child nodes, and so on. It is `0` for header and stacked header cells. |

The following example customizes the header cells and the record cells:

{% tabs %}
{% highlight c# %}
pdfExport.CellExporting += PdfExport_CellExporting;

private void PdfExport_CellExporting(object? sender, TreeGridCellPdfExportingEventArgs e)
{
    if (e.CellType == ExportCellType.HeaderCell)
    {
        e.PdfGridCell.Style.BackgroundBrush = PdfBrushes.Navy;
        e.PdfGridCell.Style.TextBrush = PdfBrushes.White;
    }

    if (e.CellType == ExportCellType.RecordCell)
    {
        e.PdfGridCell.Style.BackgroundBrush = PdfBrushes.LightBlue;
        e.PdfGridCell.Style.TextBrush = PdfBrushes.Black;
    }
}
{% endhighlight %}
{% endtabs %}

#### Customize cells based on column name

You can customize the record cells of specific columns by checking the `ColumnName` property:

{% tabs %}
{% highlight c# %}
private void PdfExport_CellExporting(object? sender, TreeGridCellPdfExportingEventArgs e)
{
    if (e.CellType == ExportCellType.RecordCell && e.ColumnName == "FirstName")
    {
        e.PdfGridCell.Style.TextBrush = PdfBrushes.Red;
    }
}
{% endhighlight %}
{% endtabs %}

<img alt="Customize cells of a column while exporting TreeGrid to PDF" src="Images/export-to-pdf/maui-treegrid-cell-exporting-event.png" width="689"/>

#### Customize cells based on node level

Use the `Level` or `Node` property to customize the cells based on the position of the node in the hierarchy:

{% tabs %}
{% highlight c# %}
private void PdfExport_CellExporting(object? sender, TreeGridCellPdfExportingEventArgs e)
{
    if (e.CellType == ExportCellType.RecordCell && e.Level == 0)
    {
        e.PdfGridCell.Style.Font = new PdfStandardFont(PdfFontFamily.Helvetica, 10f, PdfFontStyle.Bold);
    }
}
{% endhighlight %}
{% endtabs %}

## Public types

The following table lists the public types that are used for the PDF export in the `Syncfusion.Maui.TreeGrid.Exporting` namespace:

| Type | Kind | Description |
|------|------|-------------|
| `TreeGridPdfExportingController` | Class | Exports the SfTreeGrid to a PDF document and provides the export events. |
| `TreeGridPdfExportingOption` | Class | Provides the options to customize the PDF export. |
| `TreeGridRowPdfExportingEventArgs` | Class | Provides data for the `RowExporting` event. |
| `TreeGridCellPdfExportingEventArgs` | Class | Provides data for the `CellExporting` event. |
| `TreeGridPdfHeaderFooterEventArgs` | Class | Provides data for the `HeaderAndFooterExporting` event. |
| `ExportCellType` | Enum | Specifies the type of the exported cell: `HeaderCell`, `RecordCell`, `IndentCell`, or `StackedHeaderCell`. |
| `ExportRowType` | Enum | Specifies the type of the exported row: `RecordRow`, `StackedHeaderRow`, or `HeaderRow`. |
| `GridLineType` | Enum | Specifies the grid lines to export: `Horizontal`, `Vertical`, `Both`, or `None`. |

## See also

* [Export to Excel in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/export-to-excel)
* [Stacked Headers in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/stacked-headers)
* [Selection in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/selection)
* [Styling in .NET MAUI Tree Grid](https://help.syncfusion.com/maui/treegrid/styling)
