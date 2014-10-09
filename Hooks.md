All the availible Event Hooks is listed below here   
Don't know what a hook is? See: http://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/index64f4.html

# Hooks:

## Unit
### Shared:
* OnCreation (int ID)
* OnThink (float Deltatime)
* OnHealthChange (int NewHP)
* OnDamage (int Damage, DamageInstance Cause)
* OnDeath (DamageInstance Cause)
* OnActionStart (ActionInstance)
* OnActionAbort (ActionInstance)
* OnActionFinished (ActionInstance)
* OnActionState (ActionInstance, str State, list Data) //Currently only Serversided
* OnServerUpdate (Dict Attributes)
* OnGroupChange (GroupInstance New)
* OnMove (Tuple Position)
* OnMoveStop (Tuple Position)
* OnConvertStart (UnitInstance Converter)
* OnConverted (UnitInstance Converter)

### Client:
* OnMoveEffectStart (Str MoveEffectName)
* OnMoveEffectDone (Str MoveEffectName)
* OnSelected ()
* OnDeselected ()

### Server:

## Steering (steering)
### Shared:
* OnPathStart (List Path)
* OnPathAdded (Tuple Pos)
* OnPathNext (Tuple Pos)
* OnPathEnd (None None) [Will be last path later]
* OnStep (Int Delta)
* OnBreaking (Vector3D Velocity)
* OnStop (Vector3D Velocity)

## Input (renderio)
### Client:
* OnMousePressed (Int Key, Tuple Pos)
* OnMouseReleased (Int Key, Tuple Pos)
* OnMouseMove (Tuple Pos)
* OnKeyPressed (Int Key)
* OnKeyReleased (Int Key)
* OnMouseStateChanged (Int State)
* OnKeyStateChanged (Int State)

## Camera (render3dcamera)
### Client:
* OnMove (Tuple Pos)
* OnRotate (Tuple mousepos)
* OnSetPos (Tuple NewPos, Tuple OldPos)

## Render (render)
### Client:
* OnRenderFrame (Int Deltatime)