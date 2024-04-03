On 2 April 2024, I worked through the Occam source code. This resulted in PR #65. I also had a few observations about the code structure and status.

* The components of this repo are:
  * A C++ library, `liboccam`, with associated build infrastructure for both static and shared compilation.
  * A C++ source file `pyoccam.cpp`, that can be compiled to produce a Python 2.7 interface for `liboccam`.
  * A C++ command-line tool, `occ.cpp`.
  * A Python 2.7 web service `weboccam.py` and associated source files. The web service is built using the `OpagCGI` CGI framework from the Ottawa Python Author's Group.
  * HTML and other assets for the Occam website.

* There is some evidence that `pyoccam.cpp` may have been built with [SWIG](https://www.swig.org). If so, this might be explored as a way to bring that file up to Python 3 with less manual effort.

* Barring the previous solution, it looks to me like about 10-20 hours for a competent C++/Python programmer to update `pyoccam.cpp` and the associated Python infrastructure to Python 3.

* The C++ code as given did not compile on my machine. This was partly independent of my lack of Python 2.7 build tools; there were problems with `Report.cpp` in particular, but in general with the `Direction` enum, which may have been a late replacement for a formerly-integer value. I submitted PR #65 to repair these issues — it needs review.

* It would be nice to replace the web server with something better-supported than `OPagCGI`. This is not urgent, as the web interface is probably not the project's future. Once some of the other work is done, a better alternative might be to drop the web interface altogether.

* There were two PRs outstanding (for about 5 years) at the time of the review. One, PR #63, was fairly critical, fixing a potential webserver exploit. I merged it.

* There were 36 open issues at the time of the review. Most were reasonable, but not urgent. One, Issue #25, seemed urgent, possibly quietly giving wrong answers. I do not know enough RA to fix it, but someone should take a hard look at it. I flagged it with extra flags.

* The repo is quite stale, not having received serious attention in years. One or more regular maintainers are desperately needed.

In a meeting the same day, we discussed the possibility of getting the C++ library to Python 3 and then building infrastructure to incorporate it in `scikit-learn`. This should be explored further: it would possibly get some attention and help for the core codebase.