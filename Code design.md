├── bin >> contains the executables  
│   └── factor >> this is the program to run  
├── doc  
│   ├── 20140904_125033.jpg  
│   ├── 20140904_143924.jpg  
│   └── factor.tex >> it will be the LOFAR cookbook chapter  
├── factor >> all the code  
│   ├── actions >> contains one file per action, they inherit from the action.py  
│   │   ├── actions.py  
│   │   ├── calibrator.py  
│   │   ├── imager.py  
│   │   ├── ...  
│   │   └── templates >> contains the templates for parsets  
│   ├── directions.py >> parser for dealing with the direction file + related functions  
│   ├── lib  
│   │   ├── context.py >> function used with the "with" statement   
│   │   ├── direction.py >> direction class  
│   │   ├── operation.py >> general operation class  
│   │   └── action.py >> general action class  
│   ├── _logging.py  
│   ├── operations >> contain one file per operation, inherit from the operation.py  
│   │   ├── facet_calib.py  
│   │   ├── facet_comb_image.py  
│   │   ├── facet_final.py  
│   │   └── ...  
│   ├── parset.py >> parset reader and related functions  
│   └── _version.py  
├── LICENSE  
├── parsets >> example parsets  
│   ├── directions.txt  
│   └── factor.parset  
├── README.md  
├── setup.py >> install tool  
└── tools >> external programs  