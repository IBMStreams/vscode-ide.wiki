A [stream processing application](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/streaming_applications.html) is a collection of operators, all of which process streams of data. Typically, [Streams Processing Language](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.splangref.doc/doc/spl-container.html) (SPL) is used for creating Streams applications.

> Note: Mixed-mode SPL applications are supported with some caveats. For more information, see [Working with mixed-mode SPL applications](Working-with-mixed-mode-SPL-applications).

- [Creating a SPL application](#creating-a-spl-application)
- [Editing a SPL application](#editing-a-spl-application)
- [Building and submitting a SPL application](#building-and-submitting-a-spl-application)
- [Submitting a SPL application bundle](#submitting-a-spl-application-bundle)
- [Monitoring a running job](#monitoring-a-running-job)
- [Canceling a running job](#canceling-a-running-job)

## Creating a SPL application

### Procedure

1.  Bring up the [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette) and select **Create SPL Application**.
1.  Follow the prompts to create the SPL application set. Specify:
    - The location of the folder where you want to create the SPL application.
    - The namespace for the SPL application: You can use namespaces to organize your SPL code, similar to Python modules or Java packages.
    - The main composite name for the SPL application: The entry point of a SPL application is called a main composite and it is defined in a SPL source file (`.spl`).

### Results

A minimal SPL application is created in the folder location you specified. The folder structure is:

```
/+ <application-folder>
   /+ <namespace>
      /+ <main-composite>.spl
   /+ info.xml
```

Example SPL source file (`<main-composite>.spl`):

```
namespace yournamespace;

composite YourMainComposite {
  graph
    stream<rstring str> Src = Beacon() {
      // Insert operator clauses here
    }
}
```

Note that a [toolkit information model](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/toolkitinformationmodelfile.html) (`info.xml`) file is also created since a SPL application is considered a [toolkit](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/toolkits.html). This file contains the name, description, and version information about the toolkit. It also contains any dependencies that might exist on other toolkits, in the form of a list of toolkit names and versions or range of versions required.

Example `info.xml` file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<info:toolkitInfoModel xmlns:common="http://www.ibm.com/xmlns/prod/streams/spl/common" xmlns:info="http://www.ibm.com/xmlns/prod/streams/spl/toolkitInfo">
  <info:identity>
    <info:name>YourMainComposite</info:name>
    <info:description/>
    <info:version>1.0.0</info:version>
    <info:requiredProductVersion>4.3.0.0</info:requiredProductVersion>
  </info:identity>
  <info:dependencies/>
</info:toolkitInfoModel>
```

## Editing a SPL application

Once you have created a SPL application, the next step is to develop the application. For more information, see [Writing stream processing applications](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/writingapplications.html).

### Defining operators

Connect [operators](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/operators.html) together to ingest data from external data sources, process and analyze data, and write data to external data systems. SPL operators are defined in [toolkits](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/toolkits.html), which can be divided into two categories:

- Toolkits developed by IBM
  - Standard toolkit: The [SPL standard toolkit](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/tk$spl.html) (`spl`) provides a set of operators, types, and functions that are available by default to develop SPL applications. For example, here are some commonly used operators: [`Aggregate`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.relational$Aggregate.html), [`Beacon`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.utility$Beacon.html), [`FileSink`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.adapter$FileSink.html), [`FileSource`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.adapter$FileSource.html), [`Filter`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.relational$Filter.html), [`Join`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.relational$Join.html), [`Split`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.utility$Split.html), and [`Throttle`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$spl/op$spl.utility$Throttle.html). You can find samples for these operators in the [Samples Catalog](https://ibmstreams.github.io/samples/).
  - Specialized toolkits: [Specialized toolkits](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/toolkits/toolkits.html) are sets of artifacts that are developed for specific business environments and activities. Some toolkits are included with the IBM product and others are publicly available on [GitHub](https://github.com/search?q=topic:toolkit+org:IBMStreams&type=Repositories). For example, here are some commonly used toolkits: [DateTime](http://ibmstreams.github.io/streamsx.datetime/), [DPS](http://ibmstreams.github.io/streamsx.dps/), [Text](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$com.ibm.streams.text/tk$com.ibm.streams.text.html), and [TimeSeries](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.toolkits.doc/toolkits/dita/tk$com.ibm.streams.timeseries/tk$com.ibm.streams.timeseries.html).
    > Note: Specialized toolkits have certain requirements and restrictions if you use Streams in an OpenShift or Kubernetes environment. Review [Specialized toolkits](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/icp_toolkit_restrictions.html) before you develop applications with specialized toolkits to be deployed in these environments.
- Custom toolkits
  - You can create toolkits outside the context of creating applications by developing all the necessary artifacts, organizing them into namespace directories, and running the [`spl-make-toolkit`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_4.3.0/com.ibm.streams.ref.doc/doc/spl-make-toolkit.html) command to index the toolkit. For more information, see [Developing toolkits](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/creating_toolkits.html) and [Building a toolkit](Working-with-toolkits#building-a-toolkit). 
  - Toolkits can also be created by third-party developers and integrated into your application.

To use an operator from a toolkit that is _not_ part of the Streams product (e.g., a public [`streamsx`](https://github.com/search?q=topic:toolkit+org:IBMStreams&type=Repositories) toolkit), you must [add the toolkit](Working-with-toolkits#adding-a-toolkit) and [import the toolkit](Working-with-toolkits#using-a-toolkit).

### Editing features

This extension includes rich SPL code editing features ([IntelliSense](https://code.visualstudio.com/docs/editor/intellisense)).

- __Code completion__: Type `control` + `space` or a trigger character (such as the dot character (`.`)) to show a list of suggestions. You can use this to add operators using templates.
- __Find references__: To find out where a stream or operator is used within a file or workspace, right-click on it and select __Go to References__ or __Find All References__.
- __Folding__: If a closing bracket isn’t easily visible, [fold](https://code.visualstudio.com/docs/editor/codebasics#_folding) portions of code using the folding icons on the left side of the editor.
- __Bracket matching__: [Bracket matching](https://code.visualstudio.com/docs/editor/editingevolved#_bracket-matching) shows you the scope of a declaration when moving the cursor near a bracket.
- __Find problems__: Syntax errors in your code are reported in the editor and in the PROBLEMS panel at the bottom.
- __View documentation__: You can hover over any artifact, such as a parameter, stream, or operator, and its documentation is displayed if it is available.

### Selecting a Streams color theme

For an enhanced development experience, it is recommended that you set the VS Code [color theme](https://code.visualstudio.com/docs/getstarted/themes) to one of the provided themes: **Streams Light** (based on [Streams Studio](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_4.3.0/com.ibm.streams.studio.doc/doc/coverview.html)) or **Streams Dark**.

## Building and submitting a SPL application

When you have finished developing an application, build and/or submit it.

### Before you begin

If you plan to build and/or submit your application(s) from a `Makefile`, you must configure your [`sc`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_4.3.0/com.ibm.streams.ref.doc/doc/sc.html) command invocation to pull in toolkit dependencies using `-t, --spl-path=path`.

| Toolkit type | Toolkit lookup path |
| --- | --- |
| Streams product toolkits | `$(STREAMS_INSTALL)/toolkits` |
| Toolkits that were uploaded to the Streams build service (Streams 5.0+ only) | `$(STREAMS_USER_EXT)/streams-toolkits` |
| Local toolkits included the [**Toolkit Paths**](Settings) setting | `../toolkits` |

Example:

```makefile
all:
	sc -M yournamespace::YourMainComposite -t $(STREAMS_INSTALL)/toolkits:$(STREAMS_USER_EXT)/streams-toolkits:../toolkits
```

### Procedure

1.  [Add a Streams instance](Adding-a-Streams-instance) to the Streams Explorer in VS Code if you haven't already.
1.  Right-click on a `.spl` or `Makefile` file. There are three build options:
    - **Build**: Builds and downloads the application bundle(s).
    - **Build and Submit Job**: Builds and submits the application(s) to a Streams instance.
    - **Build Edge Application Image**: Builds a Docker image that can be deployed to edge systems. This requires an IBM Cloud Pak for Data deployment with edge application image builds enabled. For more information, see [Building-an-edge-application).
1.  Follow the prompts to submit the build.

> Note: In order to detect your application folder, ensure that it contains either an [`info.xml`](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/toolkitinformationmodelfile.html) or `Makefile` file. If your SPL application is defined with a namespace, then one of these files must be present in the parent folder; otherwise, one of these files must be present in the same folder as your `.spl` file.
>
> As an example, consider the following application folder layout:
>
> ```
> /+ YourAppDir                   # application folder
>    /+ info.xml                  # name, version, dependency information
>    /+ yournamespace             # namespace folder
>       /+ YourMainComposite.spl  # .spl file with the namespace yournamespace and the main composite YourMainComposite
> ```
>
> For more information, refer to the [documentation](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/appdirlayout.html).

### Results

This depends on the build selection you made.

- **Build**: The [application bundle](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/applicationbundle.html) (`.sab`) file(s) are downloaded to the application's `output` folder by default. You may [submit application bundle files](#submitting-a-spl-application-bundle) to run on a Streams instance.
- **Build and Submit Job**: Before the job is submitted to the Streams instance, you are prompted to configure the job submission. You may provide [submission-time values](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/submissionvalues.html) and specify a [job configuration overlay file](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/dev_job_configuration_overlays.html).
- **Build Edge Application Image**: An edge application image is stored in the OpenShift® internal registry. For more information, see [Building an edge application](Building-an-edge-application#what-to-do-next).

## Submitting a SPL application bundle

If you have an [application bundle](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/applicationbundle.html) file (`.sab`), you can submit it to a Streams instance.

### Procedure

1.  [Add a Streams instance](Adding-a-Streams-instance) to the Streams Explorer in VS Code if you haven't already.
1.  Right-click on an [application bundle](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/applicationbundle.html) (`.sab`) file and select **Submit Job**.
1.  Follow the prompts to configure the job submission and submit the application bundle to the Streams instance. You may provide [submission-time values](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/submissionvalues.html) and specify a [job configuration overlay file](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.dev.doc/doc/dev_job_configuration_overlays.html).

### Results

If the job was submitted successfully, it will appear in the list of jobs for the Streams instance in the INSTANCES panel of the Streams Explorer view.

## Monitoring a running job

Once an application has been submitted, you may monitor the running job using the job graph and/or the Streams Console.

### Job graph

The job graph runs in the VS Code editor. It allows you to easily visualize and monitor your Streams jobs. Streams applications are really directed graphs that analyze data as it is processed. Each node in the graph is an operator that processes data, and each link represents a stream of live data.

> You may use the job graph if your job is running in a Streams instance that is an [IBM Cloud Pak for Data deployment](https://www.ibm.com/support/producthub/icpdata/docs/content/SSQNUZ_current/cpd/svc/streams/developing-intro.html) or [IBM Streams standalone deployment](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.2.0/com.ibm.streams.welcome.doc/doc/kc-homepage.html).

Some of the useful features include:

- Monitor metrics and flow rates
- View flowing data
- Highlight nodes by branch, upstream, or downstream
- Color nodes by PE
- Set the trace level for a PE
- Download operator trace data
- Restart PE(s)
- Delete job(s)

<details><summary>Launching the job graph</summary><p>

In the INSTANCES panel of the Streams Explorer view, hover over a job and click on the **Show Job Graph** icon ![Show Job Graph icon](https://github.com/IBMStreams/vscode-ide/blob/main/images/icons/light/branch.svg?raw=true "Show Job Graph") that appears on the right. This will display the graph for the selected job.

</p></details>

<details><summary>Observe the data flowing through the job in real time</summary><p>

You can look at the data on a given stream to observe the data that is being processed or produced by an operator.

1. Hover over a link coming out of an operator node. Right-click and select **View data** > **Create new view**.
1. A dynamic view is created and a panel appears at the bottom that displays the tuples in the stream produced by the operator. Notice that the view is processed as new data arrives.

</p></details>

<details><summary>View application logs</summary><p>

All application output, including messages printed to standard out, errors, and trace data are sent to the logs.

- To view an operator’s logs, click on the trace icon in the bottom left corner of a node.
- To view the logs for an entire job, bring up the Streams Explorer view. Hover over a job and click on the **Download Job Logs** icon ![Download Job Logs icon](https://github.com/IBMStreams/vscode-ide/blob/main/images/icons/light/document--download.svg?raw=true "Download Job Logs") that appears on the right. You will be prompted to select a download location on your machine.

</p></details>

### Streams Console

The [Streams Console](https://www.ibm.com/support/knowledgecenter/en/SSCRJU_5.3/com.ibm.streams.welcome.doc/doc/console.html) is an integrated console that runs in your web browser. You can use it to manage your instance and resources, configure security, and monitor jobs from a single location. Its sleek and efficient interface also lets you quickly gain insights into the health, metrics, issues, and performance of your Streams instance.

> You may use the Streams Console for all Streams instance types _unless_ your job is running in a Streams instance that is an [IBM Cloud Pak for Data deployment](https://www.ibm.com/support/producthub/icpdata/docs/content/SSQNUZ_current/cpd/svc/streams/developing-intro.html) that does not have the Streams Console enabled.

It has the following capabilities for monitoring your jobs:

- Create queries to focus on data that you care about.
- Display the results of a query in a card. A card lets you visualize important data about your applications with tools, such as live graphs, tables, and charts.
- Create filters to refine the data that is displayed on your dashboards and logs without changing your queries
- View your instance logs based on the environment variables you define.
- Problem determination features to help you quickly find and fix errors in your applications.
- Monitoring how operators behave and guaranteed tuple processing in the cloud. Streams provides metrics to help evaluate the health of Streams services, to aid in diagnosing performance issues, and to analyze throughput of requests.

<details><summary>Launching the Streams Console</summary><p>

In the INSTANCES panel of the Streams Explorer view, hover over an instance and click on the **Open Streams Console** icon ![Open Streams Console icon](https://github.com/IBMStreams/vscode-ide/blob/main/images/icons/light/dashboard.svg?raw=true "Open Streams Console") that appears on the right. This will open the Streams Console in a web browser. To view the graph for your job, expand the **Streams Graph** card and locate your job.

</p></details>

<details><summary>Observe the data flowing through the job in real time</summary><p>

You can look at the data on a given stream to observe the data that is being processed or produced by an operator.

1. In the Application Dashboard, expand the **Streams Graph** card and locate your job.
1. Hover over a stream coming out of an operator and select **Create Dashboard View**.
1. Configure the view options and click on the **OK** button.
1. Minimize the **Streams Graph** card.
1. A new dashboard card is created that displays the tuples in the stream produced by the operator. Notice that the view is processed as new data arrives.

</p></details>

<details><summary>View application logs</summary><p>

All application output, including messages printed to standard out, errors, and trace data are sent to the logs.

1. Click on the **Log Viewer** icon on the left side.
1. Drill down to the object (job, PE, or operator) that you want to view the logs for.
1. Choose one of the log types and the log data will be displayed.
1. If you want to see the latest logs, click **Reload**.

</p></details>

## Canceling a running job

When you are finished working with an application, you may cancel the job.

### Procedure

1.  Bring up the Streams Explorer view and locate the INSTANCES panel.
1.  Hover over a job and click on the **Cancel Job** icon ![Cancel Job icon](https://github.com/IBMStreams/vscode-ide/blob/main/images/icons/light/delete.svg?raw=true "Cancel Job") that appears on the right.

### Results

The processing elements (PEs) for the job are stopped and knowledge of the job and its PEs are removed from the Streams instance. The job is also removed from the Streams Explorer view.