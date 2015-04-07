AlignGUI saves information from the stacks in a matlab structure called info.mat as it processing the data. Below is the information stored for each stack.

    version
    type
    img
      period
      stackdepth
      max_projection
      width
      height
    align
      date
      method
      tform


info.align.tform has several features.
for "turboreg_translation" it is simply a 2d matrix.



