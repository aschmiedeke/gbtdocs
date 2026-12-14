.. _mustang2_setup:

######################
How to setup MUSTANG-2
######################

Tuning
======

Detailed M2 instrument team instructions on tuning and biasing that can be used as a reference can be found here: https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/OnGbtOps.


.. admonition:: What is Tuning? 

    Tuning is MUSTANG’s rough equivalent to balancing. It has multiple channels of data and tuning is trying to ensure that the attenuation levels are all roughly equivalent. You do not need to be anywhere specific on the sky nor does MUSTANG need to be in the GBT turret for this step to be done.

    Mustang has ~256 channels, ~215 feed horns, of which about ~211 are populated. It has 4 roaches, which are a type of Field Programmable Gate Array (FPGA, which is essentially a specialized CPU for data acquisition and manipulation). These 4 roaches process 64 channels each, adding up to the 256 channels. However, since not all the feed horns are populated, some of the channels in these roaches are already unused.

    The IQ plots and many graphs for each roach represent all the different channels for each roach. Since some of those channels are unused, it’s not abnormal to see some channels that don’t look right. As long as the majority look okay, then things are working fine.


.. note:: 

    All tuning steps should take place in time before your allotted observing time. That is, before you are given control of the GBT. Allow at least one hour of time before your allotted observing time to allow for time for things to go. You can do tuning up to several hours before the allotted observing time.


1. Preparation
--------------

#. Start an observing VNC

#. Ask the operator to put you in the gateway for M2

#. Determine the observing session number for all sessions that you are tuning for.

    To do this, check the scheduling email for the project number do the following: a) ``cd /home/gbtlogs/Rcvr_MBA1_5tuning/`` then do ``ls <project_code>_*`` where the project code is AGBTXXX_XXX (not including the observing session numbers) to see what the last observing session number was for this project, b) ``ls -ltr /home/gbtdata/AGBTXXX_XXX_*``, and c) go to the `M2 observing log page <https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/NewRunNotes>`_ and see what the last observing session was for this project. Hopefully these agree and you can just increment by 1. If not, you will have to piece together what the session number is from these sources.


2. Run startup + tuning script
------------------------------

2.1 Check instrument conditions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Check that the array is cool and not cycling. Go the CLEO M2 housekeeping tab and check that the array temperature is ~400mK. Also check that the "Cycle State" on the left side of the window is IDLE and not in stages 1-5. If it is in a "stage" this means that it is cycling. If either the temperature of the array is warm or it is cycling, the array is not ready and/or not cool enough for tuning yet. 

2.2 Run tuning script
^^^^^^^^^^^^^^^^^^^^^
.. code:: bash

    /users/penarray/Public/startMUSTANG.bash projectCode_sessionNumber


where ``projectCode`` is your proposal number (e.g. ``AGBT18A_014``) and ``sessionNumber`` is your current (AstrID) session number (e.g. ``01``). The session number is **not** the source code from the DSS e-mail. It is very important to get this right or data reduction will fail to pick up the tuning which in turn affects focusing. Check https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/NewRunNotes to see how many sessions have already been observed for this project. 

.. note:: 

    It’s important when typing out your session number that the session number has two digits. For example, if this is your 9th session, type out ``AGBTProjectID_09`` **not** ``AGBTProjectID_9``. If you do the latter option then you will not be able to take data correctly.

.. note:: 
    If there are to be two MUSTANG-2 projects observed in the coming night, you should include both projects/sessions separated by a comma: 

    ``/users/penarray/Public/startMUSTANG.bash FirstProjectCode_SessionNumber,SecondProjectCode_SessionNumber``

See further documentation about ``./startMUSTANG.bash`` at https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/OnGbtOps#Newest_Method_45_25_473_472022 under the "Advanced Usage of startMUSTANG.bash heading" (e.g., how to reconnect to the tuning during observing).

If you make a mistake and get the session number wrong, after tuning is done it can be corrected by creating soft links in the same way as you do when changing projects. If you’ve accidentally mislabeled your Project ID and session number, ssh to egret using lmonctrl and type this command:

.. code-block:: bash

    cd /home/gbtlogs/Rcvr_MBA1_5tuning/

In this directory you should be able to see your projectID and session number. Simply rename it by typing:

.. code-block:: bash

    mv WRONG_ProjectID_sessionNumber CORRECT_ProjectID_sessionNumber

This will fix any issues with data acquisition.

2.3 Follow script
^^^^^^^^^^^^^^^^^
#. The script will ask you if you really want to do this: **Use the arrow keys to select yes**.
#. Then it will ask you to **enter the lmonctrl password on egret**
    .. hint::
        
        Ask the M2 instrument team if you don't know it.

#. Then the script will do the following:
    #. Log into egret and restart the manager

    #. Telnet into the iboot bar and turn on the roaches, function generator, and HEMTs

    #. Start one xterm as ``lmonctrl@egret`` and one gnome-terminal with 5 tabs running ipython sessions: one general and 4 labeled as M1-4 which tune each roach. Note that sometimes gnome-terminal fails in which case it will bring up seperate x-terms.

    #. During tuning it will ssh into each roach every 5 seconds

    #. After tuning has finished it will bring up the tuning plots

    #. Then it will set the manager into observing mode and check if data are flowing - if not it will attempt to fix this.

Tuning troubleshooting
^^^^^^^^^^^^^^^^^^^^^^
For a list of common problems and solutions see `this section of the M2 OnGbtOps wiki <https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/OnGbtOps#Common_problems_38_solutions>`_. Further, `this tuning results wiki <https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/TuningResults>`_ also lists common issues that come up during the tuning and biasing process.

.. note::

    The M2 CLEO manager -> *Housekeeping* -> *Status* is typically yellow and says "Warning" and that's ok.

One common problem is that one of the **roaches is not awake**. In this case you may see an error in the tuning process like this:

  .. image:: images/roach_connection_error.png

with the main error being "Roach is not connected."

If one of the roaches will not wake up, first ssh to it:

.. code-block:: bash

    ssh root@mustangr1-#

where \# is the roach number. It may take a while for the ssh to go through (several minutes). Once the ssh goes through, in the ipython session for that roach you can redo the tuning by doing the ``um1=startDAQ()`` command. Simply type in um1= and do the up arrow to find the command; you are looking for a command that looks like ``um1=startDAQ(rootdir=rootdir, SaveDir=SaveDir, project=proj, doVNA=False, logLevel=”DEBUG”, tuneKwds=tuneKwds,…)``. If that does not work, you will have to do restart the tuning process using the same project code and session number.

2.4 Check tuning plots
^^^^^^^^^^^^^^^^^^^^^^
Check the IQ, Flux Ramp, and Phase Response plots output by the script. See https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/TuningResults for explanations and examples of good and bad tuning results.

If the plots do not pop up in a window, you can view them by hand by doing the following:

#. In a terminal window that is NOT one for a roach or as penarray do ``cd /home/gbtlogs/Rcvr_MBA1_5tuning/``

#. ``ls -lrt``

#. Find the most recent project - lets say its AGBT26B_296_08. Within the project directory there is one folder per roach of the form mustangr1-N. Do an ls on the directory corresponding to the roach of interest. Lets say in this case its roach 3, then you would do ``ls AGBT26B_296_08/mustangr1-3/``.This will list one or more green highlighted directories - each one corresponding to a tuning attempt with a given time stamp associated to it.

#. To view the tuning plots then do ``eog /AGBT26B_296_08/mustangr1-3/tuning_attempt_directory/*.png``

2.5 Check tuning files
^^^^^^^^^^^^^^^^^^^^^^
If you have tuned for two or more M2 projects, you should check that the second and/or third tuning directories exist. To do this, `cd /home/gbtlogs/Rcvr_MBA1_5tuning/` then check that the project directories exist. Also check that within the project directories that the ``mustangr1-X`` directories have data within them beyond a ``current_tuning.txt`` file. If the project directories do not exist and/or the ``mustangr1-X`` don't have data, make the project directory a symlink (see directions above) to the first directory that has the tuning in them.


3. Check that data is flowing
-----------------------------
Go to the Mustang Manager in CLEO. Click the miscellaneous tab, and click the *Locked* on the bottom left of the window to unlock the regular features, then also unlock advanced features by clicking the *Locked* next to *Advanced Features*.

.. image:: images/01_mustang_manager_unlocking.png

Click through the channels and look for:

- The *Frame Cntr* numbers should be changing and not be really low or 0.
- The *Roach Data* numbers changing.
- The *Frame Cntr* and *Clock Cntr* columns next to the *Channel* and *Roach Data* should be similar across the 4 roaches (if they finished tuning at the same time).

If there is no data flowing in one or more roaches, you have a few potential solutions:

- You can try resending the channel numbers by going to *Num Chan*  -> enter 64 -> press enter.
- Or turn *DataXinit* off then on.
- SSH to the problematic roach(es), e.g. ``ssh root@mustangr1-1``.
- If these steps do not solve the problem, you may need to either restart the manager, or worst case, turn off data streaming (zero biases if you notice a problem after biasing the detectors) and power cycle the roaches (in the ibootbar). If after restarting the manager, the problem persists, restart the roaches (in ibootbar). If you restart the ROACHes, you will need to redo the tuning steps.

.. note:: 

    Be sure to lock the Mustang Manager back when you are done to prevent any accidental miss-clicks. You press the same *Locked* buttons as you did in the beginning of this step, only now they will appear as *Unlocked* until you click them again.


Biasing
=======

.. admonition:: What is Biasing? 

    Biasing is finding the voltage that puts the TES detectors on the transition from superconducting to normal, the point at which the resistance of the superconductor is changing with temperature (and makes a good thermometer) for measuring the power landing on the bolometer.


.. admonition:: More background information 

    The MUSTANG-2 receiver is a continuum receiver that uses a bolometric thermometer to make its measurements. Essentially, it is a highly sensitive thermometer with a filter for its bandwidth. Therefore, any photons in the bandwidth hitting the receiver will raise the temperature slightly.

    It is able to be this sensitive by taking advantage of the science behind superconductors. This can be explained using the graph below:

    .. image:: images/02_superconductor_example1.png

    This graph is for a specific superconductor, but the concept is the same, even if the exact temperature and resistance is different. Don’t pay attention to the numbers, but rather the trends.

    As you can see, the material is only superconducting at lower temperatures. Once it gets hot enough, it becomes a regular resistor, with higher resistance with higher temperatures. What the MUSTANG-2 receiver takes advantage of is the portion of the graph called the “transition edge,” the area in between the material being a regular resistor and being a superconductor. Here, the resistance changes very rapidly with even a slight change in temperature.

    What biasing does, is ensure that each roach, when observing blank sky, is set in such a way that the maximum number of channels are placed at this transition edge, in order to ensure maximum sensitivity of the receiver. You will be seeing graphs for each channel, and the point which the AI is choosing is what it believes to be the transition edge of that graph.

    Because we are only able to choose one setting for each roach, hence the attempt to simply maximize the effectiveness of all the channels, usually at the expense of certain channels in that roach.


1. Run biasing script
---------------------

All previous steps (tuning) can take place in the 1-hour prep before your allotted observing time, i.e. before you are given control of the GBT. However, **biasing must be done on blank sky**, therefore **you must have control of the telescope** for this and all subsequent steps (else just seeing the subreflector/ground spill over). You must be on your own account, logged onto titania or ariel, and also have permission to be in the gateway from the operator.

Execute bias script
^^^^^^^^^^^^^^^^^^^
.. code:: bash

    /users/penarray/Public/take_det_bias.bash projectCode_sessionNumber

where ``projectCode_sessionNumber`` is (e.g. ``AGBT18A_014_01``). 

.. note:: 

    The bias curve plots and information is stored in ``/home/gbtlogs/Rcvr_MBA1_5tuning/detbias/``. However, for your convenience a symlink has been made: ``/users/penarray/Public/link2detbias``.

Inspect the bias plots
^^^^^^^^^^^^^^^^^^^^^^
They are typically referred to as det bias files, as det bias is a shortened way of referring to the determined bias. You will see the speed of data coming going quickly and ‘Det Bias’ (in Misc tab) changing. After waiting a while (5 min or more), you will get a set of graphs.

A good set of biases will look like this:

.. image:: images/03_detbias_good_example.png

You will get 4 sets of graphs like this, one for each roach. This one is for roach D, or roach 4, as shown in the title. 

.. attention::

    See https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/TuningResults for some examples of bad detbias plots.

The solid black lines indicate the AI-decided detbias for each channel. It’s okay to see some of the lines reversed in direction (like in detectors 56 to 59 in this example) however something is wrong with that detector when it doesn’t have that general shape (such as in detector 20-23, or 60-63). Having a couple bad detectors isn’t unheard of, it’s more bothersome if a large percentage of detectors don’t look right.

.. note:: 

    If you do a skydip and there aren't many detectors alive you should check the bias plots in ``/home/gbtlogs/Rcvr_MBA1_5tuning/detbias/`` to see if one or more roaches had an incorrect bias calculated (see https://safe.nrao.edu/wiki/bin/view/GB/Pennarray/TuningResults#Incorrect_bias_curves).


Close plots
^^^^^^^^^^^
 Close plots when you're done inspecting them

Send Bias values to roaches
^^^^^^^^^^^^^^^^^^^^^^^^^^^^
In the terminal, enter ``Y`` to send bias values to roaches and anything else to ignore calculated values.
    
Note calculated values
^^^^^^^^^^^^^^^^^^^^^^
Check the Bias values in the Misc tab and record the calculated values are in the observing log. Then if the manager crashes, you know what values to re-enter.


2. Short session: Enter biases manually
---------------------------------------

If you have a short observing session, you can manually enter the biases to save some time. To do this

- unlock the manager
- roach-by-roach
    - set the *DetBias* to 5.0
    - press enter
    - wait until the blue box shows a *DetBias* of 5.0
    - then enter 1.2 into the *DetBias*

.. important:: 

    Check with an experienced M2 team member as to what the current reliable bias value is.


.. image:: images/04_setting_detbias.png

If the manager crashed and you need to re-enter the values that were previously calculated, follow the same process but put in your recorded values. 


Issues with Manager?
====================
See typicaly issues and manager documentation on the :ref:`mustang2_manager` page. In particular if you are having issues with the manager or it crashed, you will need to restart the M2 manager. See this documentation for how to :ref:`references/receivers/mustang2/mustang2_manager:Restart the manager`.


