Generic types can be made using class templates.

    struct myList1<nodeType>: implements = List specs = {append = fast}{
        void: append(me nodeType: item) <- {}
    }
    struct myList2<nodeType>: implements = List specs = {append = slow}{
        void: append(me nodeType: item) <- {}
    }

    struct GLOBAL{
        void: runProg()<-{
            me List<int: append = fast>: intList
            intList.append(5)
        }
    }