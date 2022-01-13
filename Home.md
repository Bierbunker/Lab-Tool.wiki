# You have found the Lab-Tool Wiki

## About

Lab-Tool is a python package that can be used to process and visualize data obtained primarily from physical experiments. It features:

* Error propagation using the [uncertainties](https://pypi.org/project/uncertainties) package
* Visualization using the [matplotlib](https://pypi.org/project/matplotlib) package
* LaTeX table snippets

## Getting Started

Lab-Tool is provided as python package and hosted on the [Python Package Index](https://pypi.org/project/labtool-ex2). In order to install the package please run ```pip install labtool-ex2```. If you plan on using the latex snippets you need to have the packages **tabularray** and **siunitx** installed. A full installation of **Texlive 2021** is recommended.

## Documentation

*Please note that Lab-Tool is currently under heavy development and might introduce breaking changes at any time.*

Lab-Tool currently exports a single Class named ```Project``` which can be imported using ```from labtool_ex2 import Project```.
An instance of type ```Project``` is the main object of each application using Lab-Tool, for reference you can have a look at the example projects:
* [Oscilloscope](https://github.com/Bierbunker/Lab-Tool/blob/main/oszi.py)
* [Transformator](https://github.com/Bierbunker/Lab-Tool/blob/main/trafo.py)

#### Project initialization

Creating a new project is as simple as ```project = Project("Project Name", variables, mapping, font=10)```, where the last (optional) parameter specifies the font size for rendering visualizations. ```variables``` and ```mappings``` are dictionaries that map latex representations to the variable names to be used:
```
variables = {
  "tau": r"\tau",
  "V0": r"V_0"
}
mapping = {
  "tau": r"\si{\second}",
  "V0": r"\si{\volt}"
}
```

The created ```project``` variable has the following properties:
* ```name```: The project name, used for creating directories and files
* ```gv```: The variables dictionary
* ```gm```: The mapping directory
* ```figure```: A pre-initialized matplotlib ```Figure```
* ```raw_data```: Raw data as provided
* ```data```: The data to be used for further calculation

#### Available operations

* ```load_data```: Load data from a CSV file of specific format (which won't be described here for now).
  * ```path```: The path to the CSV to load
  * ```loadnew = False```: Whether to override the current dataframe
  * ```clean = True```: Squashes data loaded by subsequent invocations

* ```find_possible_zero(identifier)```: Return an array of booleans describing whether each row of the column is approximately zero.
  * ```identifier```: The identifier of the column to query

* ```historyofseries```: Plot a histogram of a panda series
  * ```ser```: The dataframe to use
  * ```bins```: The number of bins to plot
  * ```name```: The label of the histogram

* ```print_expr```: Print a  SymPy expression in LaTeX format
  * ```expr```: The expression to print

* ```print_table```: Generate a LaTeX table of the provided dataframe (does not round values)
  * ```df```: The dataframe to use
  * ```name = None```: The name of the table

* ```print_ftable```: Generate a LaTeX table of the provided dataframe (values are rounded)
  * ```df```: The dataframe to use
  * ```name = None```: The name of the table
  * ```format = "standard"```: The table format to use
  * ```split = True```: Whether to move uncertainties to separate columns

* ```figure_legend```: Add a legend to the current figure (preferred if only one subplot is used)
  * ```kwargs```: The arguments to pass to matplotlib

* ```ax_legend_all```: Add all legends to the primary axis (preferred if multiple subplots are used)
  * ```kwargs```: The arguments to pass to matplotlib

* ```plot_data```: Plot data points on the subplot specified
  * ```axes```: The subplot to plot to
  * ```x```: Data regarding abscissa
  * ```y```: Data regarding ordinate
  * ```y```: The label to add to the legend
  * ```style = "r"```: The style to pass to matplotlib
  * ```errors = False```: Whether to plot error bars

* ```expr_to_np```: Convert any SymPy expression to a numpy function
  * ```expr```: The expression to convert

* ```apply_df```: Evaluate the expression using data loaded by the project
  * ```expr```: The expression to evaluate

* ```apply_df_err```: Evaluate the uncertainty of the expression using data loaded by the project
  * ```expr```: The expression to evaluate

* ```error_func```: Evaluate the uncertainty of the expression using the Größtunsicherheitsmethode
  * ```expr```: The expression to evaluate

* ```find_min_sign_changes```: Localize sign changes in the specified column of the dataframe
  * ```df```: The dataframe to use
  * ```identifier```: The identifier of the column

* ```probe_for_zeros```: Find sign changes in the specified column of the data loaded by the project
  * ```start```: The lower boundary of the interval
  * ```end```: The upper boundary of the interval
  * ```identifier```: The identifier of the column

* ```rms_wave```: Calculate the RMS value of the given data
  * ```x```: Data regarding abscissa
  * ```y```: Data regarding ordinate

* ```avr_wave```: Calculate the AVR value of the given data
  * ```x```: Data regarding abscissa
  * ```y```: Data regarding ordinate

* ```find_phase_difference```: Find the phase difference between two signals
  * ```t```: The phase
  * ```v```: The first amplitude
  * ```w```: The second amplitude
  * ```f```: The frequency of both signals

* ```find_phase_and_gain```: Find the phase and gain of a signal
  * ```t```: The phase
  * ```v```: The amplitude
  * ```f```: The frequency

* ```plot_function```: Plot data to the subplot specified
  * ```axes```: The subplot to use
  * ```x```: Data regarding abscissa
  * ```y```: Data regarding ordinate
  * ```expr```: The expression representing the function
  * ```label```: The label of the subplot
  * ```errors = False```: Whether to plot errorbars
  * ```style = "r"```: The style to pass to matplotlib

* ```plot_fit```: TODO

* ```savefig```: Save a plot to file
  * ```name```: The name of the file
  * ```clear = True```: Whether to clear the figure after saving

* ```add_text```: Write text at any position in a subplot
  * ```axes```: The subplot to use
  * ```keyvalue```: A dictionary of keys and values to print
  * ```offset```: The offsets in x and y in percent