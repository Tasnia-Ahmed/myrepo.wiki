#SAS codes for formatting variables

proc format;

	value	GenderF
			0 = "Male"
			1 = "Female";

	value	NoYesF
                      0 = "No"
                      1 = "Yes";

run;	