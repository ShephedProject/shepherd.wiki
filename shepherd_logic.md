# Shepherd


Shepherd is an attempt to reconcile many different tv_grab_au scripts and make one cohesive reliable data set.

It works by calling a series of scripts that grab data from a large variety of sources, and then analysing the resulting XML data sets and determining which of the many is the most reliable.
Postprocessors are also used to augment the data sets with additional information (e.g. movie information from [http://www.imdb.com], HDTV programming from [http://www.dba.org.au] etc.).

When switching between data sources, Shepherd's reconciler also tries to ensure that programme names are consistent.  e.g. if you're used to recording a programme called _"House"_ yet a different data source names it as _"House, M.D."_, Shepherd is smart enough to remember the original name and substitute it. No configuration is necessary to enable this; it happens automatically.

Shepherd is designed to be _future proof_, never requiring manual intervention once initially installed and configured.  Shepherd will automatically update itself with fixes, enhancements and additional _plugin_ components as and when they become available.


## How it works

Shepherd is made up of multiple scripts each with their own function:

 * *_shepherd*_ _(tv_grab_au)_ (source:trunk/applications/shepherd) manages the process of checking for updates, parsing options, maintaining (centralized) logging, centralized configuration and the calling individual grabbers, reconcilers and postprocessors:
   * it decides what _grabbers_ to call (and in what order),
   * whether additional _grabbers_ need to be called to fill in any missing data,
   * it remembers what _grabbers_ it has used in the past, and whether they can fulfill data requirements with minimal use of resources (it knows if a grabber uses _caches_ data and can therefore verify data at relatively minimal cost)
   * once there is sufficient guide data it will call a _reconciler_ to distill any overlapping data down to a consistent form (e.g. multiple grabbers may have provided data for the same channel on the same day)
   * _postprocessors_ will then be called to augment the guide data in some manner.
   * at each stage (grabbing, reconciling, postprocessing), the [XMLTV](http://xmltv.cvs.sourceforge.net/xmltv/xmltv/xmltv.dtd?view=markup) data is inspected to ensure it is still valid (and complete). Any corrupt or bogus data will be discarded ensuring failure of individual components won't result in bad data.
   * Analysis and processing of data in the grabbing and reconciling stages can be tuned via various [policy](Policies) directives. 

 * multiple *_grabber*_ scripts _(source:trunk/grabbers/)_ implement the fetching of data from multiple sources (typically one source per grabber script). Grabbers themselves are standalone compliant to the [tv_grab](http://xmltv.org/) [XMLTV specification](http://xmltv.cvs.sourceforge.net/xmltv/xmltv/xmltv.dtd?view=markup).

 * multiple *_reconciler*_ scripts _(source:trunk/reconcilers/)_ are used to reconciler overlapping data. Typically only one reconciler is used at a time, although multiple reconcilers are supported for handling an individual reconciler failure. If no reconcilers seem to work, shepherd falls back to [basic concatenation](http://xmltv.cvs.sourceforge.net/xmltv/xmltv/filter/tv_cat?view=markup) of grabber data.

 * multiple *_postprocessor*_ scripts _(source:trunk/postprocessors/)_ are used to postprocess the output data. Postprocessors typically augment data in some way - e.g. an [Internet Movie Database](http://www.imdb.com/) postprocessor may augment movie data by adding plot / cast / credits / ratings / trivia data.

While shepherd and its associated scripts and script interactions may be somewhat complex, running shepherd should not be that difficult. [Initial installation](Installation) requires little more than downloading one script, installing a handful of dependencies and running the script. All scripts are then installed in one common tree which Shepherd will then maintain automatically.
[Configuration](Configuration) of global items such as channels and XMLTV IDs should only be necessary once.