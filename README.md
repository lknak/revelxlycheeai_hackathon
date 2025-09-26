# 🎩🤵 Alfred – The Clumsy Robot Butler

## 🍽️ Project Description  
We built **Alfred**, a humanoid robot butler prototype. Alfred can pick, place, and carry objects (e.g. a Stanley Cup on an IKEA tray) inside **Isaac Sim**.  

We trained Alfred using **NVIDIA Gr00t** – and collected synthetic data in our Isaac Sim environment as well as through **Meta Quest VR-glasses**.  

---

## 🛠️ Tech Stack  

- **Simulation:** NVIDIA Isaac Sim  
  - Items: Unitree G-1 humanoid, REVEL assets (IKEA tray, Stanley Cup, resized trash bin (as drinking glass))
- **Utility:** Meta Quest VR  
- **Training:** NVIDIA Gr00t, Hugging Face Transformers  
- **Compute:** RTX 4090 (local), NVIDIA H100 (Brev cloud)  

---

## 📂 Codebase  

Required dependencies and repos (see submodules)

- [NVIDIA Isaac Sim 5.0](https://github.com/isaac-sim/IsaacSim)  -> Base simulation application
- [NVIDIA Isaac Lab](https://github.com/isaac-sim/IsaacLab)  -> Environment management 
- [NVIDIA Gr00T](https://github.com/NVIDIA/Isaac-GR00T)  -> Brains
- [Unitree Isaac Lab](https://github.com/unitreerobotics/unitree_sim_isaaclab)  -> used for synthetic data generation as well as VR
- [Unitree SDK](https://github.com/unitreerobotics/unitree_sdk2_python)  -> base utilities for VR
- [Meta Glasses – Unitree XR Teleop](https://github.com/unitreerobotics/xr_teleoperate)  -> teleoperation

---

## 🚀 Instructions  

1. In **Isaac Lab**, work with our created environments (envs + scripts) for:  
   - data generation  
   -  training (Gr00t finetuning new embodiment)
   - evaluation (multiple envs in parallel)
   - hospital (single showcasing env) 

2. **Generate synthetic data:** following our pick&place cycle structure
   ```bash
   python record_gn1.py
   ```

This creates a folder with videos + parquet data in a `lerobot` dataset format.

3. **Aggregate multiple runs into a `lerobot` dataset for GR00T:** using multiple batches of generated data

   ```bash
   python create_dataset.py
   ```

4. **Train a model** in **Isaac-GR00T** using a new embodiment:

   * Follow `3_1_new_embodiment_finetune.ipynb`

   * For **LoRA finetuning**:

     * RTX 4090 is sufficient (but weak performance) -> set LoRA rank etc. in notebook

   * For **full finetuning**:

     * Use H200 (e.g. batch size 140 with 10k samples until convergence).

5. **Evaluate the model:**

   ```bash
   python run_tray_gn1.py
   ```

   Run this in the hospital scene.

---

## 🔮 Outlook

While Alfred is still a bit clumsy today, the same architecture can scale to:

* 📦 **Warehouse logistics**
* 🏭 **Automated pick & place in factories**
* 🏠 **Household robotics** (fetching slippers, coffee delivery, etc.)

---

## 📸 Demo Screenshots

| ![Data Generation](demo/robo_dg.png) | ![Hospital Scene](demo/robo_hospital.png) | ![Evaluation Scene](demo/robo_eval.png) | ![Robot Waiter](demo/robo_waiter.png) |
|--------------------|-------------------|-----------------------|----------------|