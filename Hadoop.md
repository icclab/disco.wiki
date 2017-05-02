![Hadoop Logo](/icclab/disco/blob/gh-pages/public/pictures/hadoop-logo.jpg)

[Apache Hadoop](http://hadoop.apache.org/) is a Big Data processing framework. It was the first large open-source implementation of the [MapReduce](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) pattern invented by Google. Hadoop is nowadays a quasi-standard in distributed Big Data computing.

Hadoop can execute applications written in any programming languages as long as they are conform to the required interface. At this place, a short introduction is given for Hadoop. For a more extensive tutorial, please refer to the official [Hadoop Tutorial](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html).

After installing the Hadoop framework, its web interface can be accessed over the port 8088: http://&lt;deployment IP&gt;:8088. HDFS, the distributed file system which comes with Hadoop, is accessible over http://&lt;deployment IP&gt;:50070. Over Hadoop / YARN's web UI, you can check the currently executed and finished jobs. Over the HDFS web UI, you can check the status of HDFS and the saved files.

The currently deployed version through DISCO is Hadoop **2.7.1**.

# Start a Hadoop Job

Starting a Hadoop job is very easy: you just have to access the command line on the master node. (any other client with the Hadoop client would be possible too, though you would have to enter the Resource Manager endpoint in the command) With the following command, you can start the Hadoop job:

`bin/hadoop jar wc.jar WordCount /user/joe/wordcount/input /user/joe/wordcount/output` 

wc.jar is the path to the jar file to execute, WordCount is the class which contains the actual code. After that, the input and output paths are given. These depend on the executed class, of course.

**Note**: the output directory must not exist yet, else, Hadoop will fail.

This command is a blocking command and you will the the status of the job execution on the terminal.

# Checking the job

Over the mentioned web interface, you can check that the job has been submitted successfully. You can even check the job status over the command line:

`mapred job -list`

With this command, all currently executed jobs should be listed.

# Killing a job

If a job got stuck, you can kill it with the command

`mapred job -kill <jobid>`

The job id is listed with the previous command.

# Accessing the result

You can access the result of a completed MapReduce job on HDFS. For this, you will need the most basic HDFS commands:

`hdfs dfs -ls /output/directory # list the output directory`

`hdfs dfs -get /path/to/file /local/filename # copy file from HDFS to local filesystem`

`hdfs dfs -put /local/filename /path/in/hdfs # copy file from local filesystem to HDFS`

There are many more commands how to access HDFS. Please refer for those to [File System Shell Guide](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/FileSystemShell.html).