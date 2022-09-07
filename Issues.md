# Encountered Issues

## Issue: Cups are spawned into wrong world position after tracker is lost

Solution: Change ARCamera.VuforiaBehavior.WorldCenterMode from *DEVICE* to
*FIRST_TARGET*
