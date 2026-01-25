Steps to build TestComponent:
============================
1) Add "ccsp-testcomponent.bb" under "../meta-rdk/recipes-ccsp/ccsp" path
2) Create folder names "files" under "../meta-rdk/recipes-ccsp/ccsp" path
3) Copy CcspTestComponent.tar.gz (source code of TestComponent) to the "../meta-rdk/recipes-ccsp/ccsp/files" path

Build TestComponent:
===================
bitbake ccsp-testcomponent

The "test_component" binaries will be generated in the path,

../build-xxx/tmp/work/arm1176jzstb-rdk-linux-uclibceabi/ccsp-testcomponent/1.0-r0/image/usr/bin/test_component
../build-xxx/tmp/work/arm1176jzstb-rdk-linux-uclibceabi/ccsp-testcomponent/1.0-r0/image/usr/ccsp/testcomponent/TestComponent.xml

---------------------------------------------------------------------------------
|                                                                               |
|                       Steps to Run the Test Component                         |
|                                                                               |
---------------------------------------------------------------------------------

1) Push the test component binaries to the device:
=================================================
        # cd /nvram
	    # mkdir TestComponent
    	# cd /nvram/TestComponent
        # rm -f test_component
        # rm -f TestComponent.xml
        # tftp -gr test_component <tftp server ipaddress>
        # tftp -gr TestComponent.xml <tftp server ipaddress>
        # chmod -R 777 test_component
        # chmod -R 777 TestComponent.xml

2) Start the test component process:
===================================
        # ./test_component -subsys eRT.

3) Check the status of the process:
==================================
        # ps | grep test_component

Dmcli Commands:
==============

Check using dbus Path
=====================
dmcli eRT getv com.cisco.spvtg.ccsp.testcomponent.

To get List of Paramters:
========================
dmcli eRT getv Device.TestComponent.

Get & Set a Parameter:
=====================
dmcli eRT getv Device.TestComponent.TestSampleParamUlong
dmcli eRT setv Device.TestComponent.TestSampleParamUlong uint 20

dmcli eRT getv Device.TestComponent.TestSampleParamUlong