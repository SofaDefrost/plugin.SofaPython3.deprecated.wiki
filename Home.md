## On going features:

### Execution environement: 

- SofaPython3 is a plugin to include a python3 environment in a Sofa scene [DONE],
- Sofa and SofaRuntime are the python module that can be imported in any python interpreter (python3, ipython, jupyter)[DONE], 

### Sofa module: 

Expose the base Sofa object to make a scene. 
- binding of BaseObject, BaseNode, Base, BaseData [DONE] 
- copy-less API to access the sofa Data containers [WIP] 

### SofaRuntime:

- access the runtime specific 
- copy less API to access BaseData container with numpy
- docstring documentation auto-generated from Sphinx


On essaye d'améliorer la doc (auto-complétion dispo dans les éditeurs, docstrings, sphynx / readthedocs
Nouveaux bindings (amélioration des bindings de Base / BaseObject / Node... bindings de l'AdvancedTimer)
lancement de scènes depuis runSofa, depuis n'importe quel interpréteurs
Possibilité d'interagir depuis matlab?
SVP venez donner un coup de main! pleins de choses à faire encore. venez compiler / lancer les tests et donnez votre feedback (manque-t-il des choses dans la doc? des problèmes particuliers?
TODO: bindings de fonctionalités spécifiques (manipulation de la GUI (runSofa2), lancement d'un environnement graphique en full python, ...

Example implementing a full python runSofa: 
```python
#!/usr/bin/python3

import sofaenv
import math

import Sofa
import SofaRuntime
from Sofa.Types import Vec3



class MyC(Sofa.Controller):
        def __init__(self, *args, **kwargs):
                Sofa.Controller.__init__(self, *args, **kwargs)
                self.target = kwargs["target"]
                
        def onEvent(self, e):
                self.target.position.value *= 1.05
                #print("TT : "+str(self.target.position.value))
                
def createScene(root):
        root.addChild("Child1")
        print("NODE ==============")
        print("TYPE: " + str(type(root.Child1)))
        print("TYPE: " + str(dir(root.Child1)))

        root.addObject("DefaultAnimationLoop")
        root.addObject("DefaultVisualManagerLoop")
        root.addObject("MeshObjLoader", name="loader", filename="mesh/Armadillo_simplified.obj")
        root.addObject("MechanicalObject", name="dofs", template="Rigid3", position=[[0.0,0.0,0.0,1.0,0.0,0.0,1.0]])
        
        print("MESH LOADER ================")
        print("TYPE: " + str(type(root.loader)))
        print("TYPE: " + str(dir(root.loader)))


        root.addObject("OglModel", name="visual", src=root.loader.getLink())
        root.addObject("RigidMapping", name="mapping", input=root.dofs.getLink(), output=root.visual.getLink())
        root.addObject("LightManager")
        root.addObject("SpotLight", position=[-7.0,0.3,20])
        root.addObject("InteractiveCamera", name="camera")
        root.addObject(MyC(target=root.dofs))
        return root


if __name__ == "__main__":
        from backend_pygame import show

        SofaRuntime.importPlugin("SofaAllCommonComponents")
        scene = createScene(Sofa.Node("root"))

        Sofa.Simulation.init(scene)
        
        
        print("TYPE: "+str(type(Sofa.Core.BaseCamera(scene.camera))))
        p = show(scene, scene.camera)

        for i in range(10000):        
                Sofa.Simulation.animate(scene, 0.1)

        p.join()
```python
