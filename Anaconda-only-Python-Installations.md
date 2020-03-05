# Handling Python installed by Anaconda

Specifically for Jupyter kernels that are loaded via Python - like the [IPython kernel](https://ipython.readthedocs.io/en/stable/install/kernel_install.html) - it is launched via the Python executable.  What we have found is that if you do an installation of Anaconda that doesn't add entries to your `PATH` environment variable (which is the recommended setup), StatTag can launch the IPython kernel but it will not fully load.

Remember that a Jupyter kernel is launched as an executable, using the `argv` values in the kernel's `kernel.json` file.  This can work on an Anaconda-only install because the `kernel.json` may contain the fully qualified path to Python to be able to invoke it.  For example:

```
{
 "argv": [
  "C:\\ProgramData\\Anaconda3\\python.exe",
  "-m",
  "ipykernel_launcher",
  "-f",
  "{connection_file}"
 ],
 "display_name": "Python 3",
 "language": "python"
}
```

So even though `python.exe` isn't in our `PATH`, we can run it because the full path is specified.  However, there are other dependencies that a Jupyter kernel has, which in turn requires other Anaconda paths.  Specifically, we can see this with the ZeroMQ library.