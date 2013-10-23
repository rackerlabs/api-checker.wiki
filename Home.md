## API Checker ##

The API Checker library allows checking a rest servlet against a contract written in WADL. The library is meant to be used within a servlet filter a sample servlet filter is in the filter directory.

CLI utilities exist to support the ability to convert a normalized WADL to the CheckerFormat, and from WADL to dot format.

The API Checker library has the following phases to create a validator given a WADL:

    Phase 1: Normalize the WADL
    Phase 2: WADL to CheckerFormat (custom XML format)
    Phase 3: CheckerFormat to State Machine

### Phase 1: Normalize the WADL ###

A WADL may have external resources (XSDs, other WADL references) that are needed in order to produce a complete state
machine to support the validation of a request.  The normalize phase will resolve all external resources and generate a
single wadl file that can then be used by Phase 2.

> Development Tips
>
> To manually normalize a WADL to support testing of phase 2:
>
>    1. Clone the wadl-tools repository
>        $ git clone git@github.com:rackerlabs/wadl-tools.git
>    2. Normalize your WADL using the wadltools utilities (cloned from github)
>        $ wadl-tools/bin/normalizeWadl.sh -w {location of your wadl file} -f tree


### Phase 2: WADL to CheckerFormat ###

checker-builder.scala: WADLCheckerBuilder

Transforms normalized WADL using a number of stylesheets into the CheckerFormat (XML).  Configuration
flags influence the checks that are added to the generated CheckerFormat XML.  Stylesheets used by WADLCheckerBuilder
include: raxRoles.xsl, builder.xsl

CLI utility: Wadl2Checker

### Phase 3: CheckerFormat to State Machine ###
dot-builder.scala: WADLDotBuilder

Create the state machine from the CheckerFormat.  The state machine is then used by the validator to validate requests.
State machine is created from CheckerFormat XML using the checker2dot stylesheet.

CLI utility: Wadl2Dot