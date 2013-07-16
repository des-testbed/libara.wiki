If you want to build libARA and run the OMNeT++ simulations in a headless environment (e.g. over ssh) you need to take care of some additional things.

If you do need OMNeT++ simulations
----------------------------------

At first you can build OMNeT++ on such a machine using
```
NO_TCL=1 ./configure ; make
```

When you want to build libARA, you can decide if you want to use another compiler than clang.
Our main compiler is still clang but setting ``CXX = gcc`` in the [Makefile](https://github.com/des-testbed/Ara-Sim/blob/master/Makefile) should also work.

You may have trouble if your GNUmake version is too old (< GNU Make 3.82) you also need to add ``$(INETMANET_FOLDERS_INCLUDE)`` to the Makefile target ``$(OUTPUT_DIR)/%.o: %.cpp``
The whole [target](https://github.com/des-testbed/Ara-Sim/blob/master/Makefile#L304) should then look like this:

```Make
#
# Builds most of the cpp files (omnetARA & omnetARATest cpps are handled above)
#
$(OUTPUT_DIR)/%.o: %.cpp
        @$(MKPATH) $(dir $@)
        @echo "Compiling $<";
        @$(CXX) $(CFLAGS) $(INCLUDE_PATH) $(ADDITIONAL_INCLUDES) $(INETMANET_FOLDERS_INCLUDE) -c $< -o $@
        @$(CXX) $(CFLAGS) $(INCLUDE_PATH) $(ADDITIONAL_INCLUDES) $(INETMANET_FOLDERS_INCLUDE) -MM -MT $@ $< > $(OUTPUT_DIR)/$*.d;
```

After you did all of this you can build libARA and OMNeTARA via

```
make HEADLESS=TRUE
```

If you only need libARA code
----------------------------

This one is easy. Just build libARA via
```
make NO_OMNET=TRUE
```