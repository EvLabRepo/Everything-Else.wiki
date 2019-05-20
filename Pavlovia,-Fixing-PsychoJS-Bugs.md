## Background
Since Pavlovia is actively under development, there are some bugs that may prevent your auto-generated PyschoJS from running. The following documentation will cover solutions to these bugs.

## Undefined variable name <varname> (corresponding to a html/resources/conditions.csv variable)
Three steps are needed to overcome this.

1. Initialize global variables that are being used in the csv file. Example:
var cueLocation = [0.3,0]

2. PsychoJS sometimes imports "$" to the csv header variables. This needs to be parsed. The following function can clean this:

function cleanObject(obj){
  var cleanedObject = {};
  for (var att in obj) {
 	//console.log(obj[att])
    if (att.includes("$")) {
      cleanedObject[att.replace("$","")]=obj[att];
    } else {
      cleanedObject[att]=obj[att];
    }
  }
  return cleanedObject
}

Apply this function in the auto-generated importConditions(loop){} function, usually located near the bottom of the page:
function importConditions(loop) {
  const trialIndex = loop.getTrialIndex();
  return function () {
    loop.setTrialIndex(trialIndex);
    psychoJS.importAttributes(**cleanObject**(loop.getCurrentTrial()));
    **cueLocation[0] = window["cueLocation"];**
    **target_location[0] = window["target_location"];**
    return Scheduler.Event.NEXT;
    };
}


3. Update your global variable, extracting from the **window** environemnt variable. See bolded window variable above.

