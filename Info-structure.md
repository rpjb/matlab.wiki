### Structure

AlignGUI saves information from the stacks in a matlab structure called info.mat as it processing the data. Below is the information stored for each stack.

    version
    type
    img
      period
      stackdepth
      max_projection
      width
      height
      frames
    align
      date
      method
      tform
      referenceimage
    metadata
      isstack
      manualcheck
    cells
      datesaved
      numcells
      cellcontours
      celltraces
      celltrace
    stim
      types
      onsets
      duration

### Description    

    version
      0.11, set during invocation of GrabImgType (after clicking alignment).
      0.4, set after alignment.
      0.5, set after update_info.
      0.55 set after plotting cells.
    type
      set during invocation of GrabImgType (after clicking alignment).
    img.period
      set during invocation of getframeperiod/getepiframeperiod/getolympusframeperiod (after clicking alignment).
    img.stackdepth
      set during invocation of getolympusstackdepth (after clicking alignment).    
    img.max_projection
      set during update_info
    img.width
      set during update info
    img.height
      set during update info
    align.date
      set after alignment.
    align.method
      set after alignment.    
    align.tform
      set after alignment.


info.align.tform has several features.
for "turboreg_translation" it is simply a 2d matrix.


