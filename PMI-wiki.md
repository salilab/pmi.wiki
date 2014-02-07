Tutorials
=========
See a  [tutorial](http://nbviewer.ipython.org/github/salilab/pmi/blob/master/examples/rnapolii/crosslink/tutorial.ipynb?create=1) (still in construction) 
Script Snippets
===============
Examples on using representation.py

```
    examples:

    1) Create a chain of helices and flexible parts

    c_1_119   =self.add_component_necklace("prot1",1,119,20)
    c_120_131 =self.add_component_ideal_helix("prot1",resolutions=[1,10],resrange=(120,131))
    c_132_138 =self.add_component_beads("prot1",[(132,138)])
    c_139_156 =self.add_component_ideal_helix("prot1",resolutions=[1,10],resrange=(139,156))
    c_157_174 =self.add_component_beads("prot1",[(157,174)])
    c_175_182 =self.add_component_ideal_helix("prot1",resolutions=[1,10],resrange=(175,182))
    c_183_194 =self.add_component_beads("prot1",[(183,194)])
    c_195_216 =self.add_component_ideal_helix("prot1",resolutions=[1,10],resrange=(195,216))
    c_217_250 =self.add_component_beads("prot1",[(217,250)])


    self.set_rigid_body_from_hierarchies(c_120_131)
    self.set_rigid_body_from_hierarchies(c_139_156)
    self.set_rigid_body_from_hierarchies(c_175_182)
    self.set_rigid_body_from_hierarchies(c_195_216)

    clist=[c_1_119,c_120_131,c_132_138,c_139_156,c_157_174,c_175_182,c_183_194,c_195_216,
      c_217_250]

    self.set_chain_of_super_rigid_bodies(clist,2,3)

    self.set_super_rigid_bodies(["prot1"])
```

Frequently Asked Questions
==========================

**what is get_particles_to_sample() ?**

it is a dictionary, containing as a key the type of particle ("Nuisance","Floppy",RigidBody", etc.)
and as value a tuple that has the list of particles and the displacements values (gammaxtrans) used to construct a MonteCarloMover.
This method is called by IMP.pmi.MonteCarlo to construct the serial mover, which is a list of 
moves that must be perfomed at each Monte Carlo step. When Monte Carlo is constructed, it queries
to the passed sampled_objects whether they have any particle to sample. The key is used to 
understand what mover MonteCarlo must construct (RigidBodyMover, BallMover, XYMover, NormalMover, etc.).

**how can I implement a new mover?**

```
SAXS.get_particles_to_sample():
        ps["Rigid_Bodies_SimplifiedModel"]=(self.rigid_bodies,self.maxtrans_rb,self.maxrot_rb)
        ps["Nuisances_1"]=([self.nuisance1],self.nuisance1_standard_deviation)
        ps["Nuisances_2"]=([self.nuisance2],self.nuisance2_standard_deviation)
        .....
        ps["DrawFromDistribution_particle_1"]=([self.draw_from_distribution_particle1],self.SAXS_restraint (????) )
        ps["DrawFromDistribution_particle_2"]=([self.draw_from_distribution_particle2],self.SAXS_restraint (????) )
        .....
        return ps

MonteCarlo.__init__():
        .....
                if "DrawFromDistribution" in k:
                    mvs=self.get_draw_from_distribution_movers(pts[k][0],pts[k][1])
                    for mv in mvs: mv.set_name(k)
                    self.mvs+=mvs

.....

MonteCarlo.get_draw_from_distribution_movers(self,particles,restraint):
        mvs=[]
        for particle in particles:
            mvs.append(restraint.get_draw_from_distribution_mover(particle))
        return mvs
```


**If I want to add some output, is it enough to just add a line in
get_output() ?**

Yes, output is a simply a dictionary. Create your personalized keys:
```
output["MyKey"]=str(myvalue)
```

**the ReplicaExchange swap ratios are looking too high**
```
imp-process-output -f stat.0.out -s ReplicaExchange_SwapSuccessRatio
# ReplicaExchange_SwapSuccessRatio
>        0.85393258427
>       0.844444444444
>       0.838095238095
>       0.830188679245
>       0.820143884892
>       0.814285714286
>       0.811188811189
>       0.805555555556
>        0.78527607362
>       0.780487804878
```

It looks like the highest temperature wants to be higher. Trial and error
until you get something between 0.40 and 0.60.
Look at every replica also (not only one). Another important thing is whether
all replicas sample both the lowest temperature and the highest one.
Cehck for these keywords using `pmi/pyext/src/process_output.py`:
```
ReplicaExchange_MinTempFrequency
ReplicaExchange_MaxTempFrequency
```