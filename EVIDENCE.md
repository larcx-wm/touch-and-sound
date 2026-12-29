# What was found: Touch and sound

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Real interest. Daimon raised several hundred million yuan in December 2026 (https://www.unite.ai/hundreds-of-millions-of-yuan-flow-to-daimon-robotics-in-strategic-round/). The Dexterous Tactile World Model paper cut underestimated hand motion from 23% to 9% by adding glove touch data (https://arxiv.org/abs/2609.34286). Shuixiang says it is delivering a million-hour-scale order, though not specifically for touch (https://news.pedaily.cn/202612/573360.shtml).

## Who might pay
Robot-hand and assembly companies, and world-model labs buying training data. They already have several suppliers, mostly in China.

## What the second check changed
The status stays, but the main evidence changes. The first answer led with Daimon-TWM, which a buyer cannot simply get: a third-party listing shows closed weights, and a Chinese article says it is built from a touch-reasoning language model (Touch-R1) and an action model that also predicts touch (UniTacVLA). The first answer missed TouchWAM from PHANES AI, the company it knew only from a round-up under the name Poxiao Intelligence. TouchWAM is a real match with released files. Two other claims were too strong. First, sound is not only research in world models generally: NVIDIA says its Cosmos 3 world models process and generate audio along with video and actions. Contact sound for robot hands is what remains in papers. Second, the simple alternative does not clearly win. In UniTacVLA's test on one USB-plugging task, adding touch as an input raised success from 18% to 30%, and later adding touch prediction raised it from 36% to 52%. Promise drops to 1 because touch is now covered by funded companies, a released model, free data and paid data, and no buyer was found for contact sound.

## Closest matches
- [TouchWAM (PHANES AI, 破晓智能)](https://arxiv.org/abs/2612.09653) (company, same): A robot world-action model that predicts future video, actions and touch, trained on 8,048 hours; it reports 60.1% success on ten real tasks against 45.8% for the best rival, and removing touch lowered one simulated test from 69.3% to 63.9%.
- [TouchWAM code and weights](https://raw.githubusercontent.com/PhanesAI/TouchWAM/main/README.md) (open source, same): Public code, model weights and data for TouchWAM; the licence is non-commercial, so commercial users need separate permission.
- [UniTacVLA (behind Daimon-TWM, according to a Chinese article)](https://arxiv.org/html/2606.31723) (paper, near): A robot action model that also predicts future touch; on one USB-plugging task success went from 18% to 30% with touch input, then from 36% to 52% when touch prediction was added.
- [WorldArena 2.0](https://arxiv.org/abs/2605.17912) (paper, same): A public benchmark that tests how well robot world models predict touch as well as video, and also runs some tests on a real robot.
- [NVIDIA Cosmos 3](https://raw.githubusercontent.com/NVIDIA/cosmos-framework/main/README.md) (open source, near): NVIDIA's public framework for world models that process and generate language, images, video, audio and actions together; the page does not claim contact sound for robot hands.
- [Hear the Contact](https://arxiv.org/abs/2612.09437) (paper, same): Learns a model that predicts the sound a robot hand's contact will make and uses it to plan the hand's motion; in simulation, timely contacts rose from 13% to 91%.
- [SoundMimic](https://arxiv.org/abs/2612.09444) (paper, same): Trains a robot hand controller through a learned model of contact sound, so the hand reproduces both the motion and the sound of a human demonstration.
- [Daimon-TWM article (AREX)](https://www.arex-research.com/articles/7bce786c-bea6-44c9-819c-527068a6b05d) (other, near): A Chinese article saying Daimon-TWM combines the Touch-R1 and UniTacVLA reports and that part of Daimon's touch dataset is openly available.
- [Daimon Robotics (Daimon-TWM, Daimon-Infinity)](https://roboticsandautomationnews.com/2026/09/29/daimon-robotics-launches-tactile-ai-model-to-give-robots-a-sense-of-physical-interaction/105287/) (company, same): Shenzhen touch-sensor company that launched what it calls a tactile-grounded world model, meant to anticipate force, friction, deformation and slipping; no price, release terms or independent results were found, and its own site could not be opened.
- [Shuixiang Technology (水巷科技)](https://news.pedaily.cn/202612/573360.shtml) (company, same): Sells real-work recordings that capture sight, audio, inertial readings, touch and full-body motion together, and says its customers include leading world-model companies (company claims in a funding article).
- [GenRobot AI (简智机器人)](https://www.genrobot.ai) (company, same): Sells human-skill data with images, voice, touch and motion, including three-axis force at the fingers; a November 2026 funding article says it serves robot-model and world-model makers.
- [TouchWorld (Harbin Institute of Technology Shenzhen and PHANES AI)](https://arxiv.org/html/2607.07287) (paper, same): Robot hand system with a world model that predicts future touch; its own ablation says removing touch input hurts most, while removing the touch world model hurts less.
- [What Can Latent World Models Know? (PokeWorld)](https://arxiv.org/abs/2607.27017) (paper, same): Trains hidden-space world models on objects that look identical but differ in mass, drag and stiffness, and finds stiffness becomes readable only when the model must predict touch, not when touch is just an input.
- [JEP-AV / AVJ-WM](https://arxiv.org/abs/2611.37579) (paper, same): A JEPA that learns from video and audio together, plus a world model on top that predicts future sight and sound and plans toward image or sound goals.

## Turned out not to match
- Daimon-TWM: 'same' is too generous. It is announced and described as a world model, but a third-party listing says the weights are closed, no price was found, and an article says it is built from a touch-reasoning language model and an action model that predicts touch.
- TouchWorld used as proof that touch input does most of the work: its paper does say removing touch input hurts most, but UniTacVLA's table shows a larger gain from predicting touch than from touch input on its one ablated task, so the question is open.

## World model companies whose pages mention it
- [LatentVerse](https://kr-asia.com/latentverse-takes-a-third-path-beyond-vla-and-world-models-for-embodied-intelligence) (announced only): UTAM is designed with a fast touch part that corrects grip force and posture during contact because cameras miss slipperiness and softness; this covers touch only, not sound, and the model was still in training.
- [Maxinsights](https://www.maxinsights.ai/) (sells it, partly): Not confirmed on the page: the supplied description says its recordings include touch and force, but the readable part of the site does not mention them, and sound is not mentioned anywhere.
- [Odyssey](https://odyssey.ml/introducing-starchild-1) (does it in house): Starchild-1, shown as a preview, generates matching sound and video live in one model as the user interacts; touch, force and weight are not covered.
- [RLWRLD](https://www.rlwrld.ai/en/rldx-1) (sells it): The RLDX-1 control model takes in touch and joint-force signals as their own stream and predicts future force alongside the robot's actions; sound is not mentioned.
- [ShengShu Technology](https://arxiv.org/abs/2608.30237) (does it in house): Motus2 adds touch feedback to its world model for tasks that depend on contact; sound is not mentioned for the robot model.
- [Rhoda AI](https://www.rhoda.ai/research/giving-robots-a-sense-of-touch) (does it in house): It built its own touch sensor and extended its model to predict future touch signals, so a robot can find and handle objects without cameras; sound is not covered.
- [Inverse Matrix Technology (Physis)](https://physis.inc/) (does it in house): It says Physis-v0.1 puts video, 3D point data, force and touch into one shared internal state; sound is not mentioned.
- [InstAdapt (瞬适科技)](https://instadapt.com/news/seed-round.html) (does it in house): It adds touch to its world model to sense slipping, jamming and poor insertion, and claims success rose by more than 30% on some contact-heavy tasks; sound is not mentioned.
- [Poxiao Intelligence (破晓智能)](https://news.qq.com/rain/a/20260803A09E9W00) (announced only): Its technical plan is a world model that aligns and combines vision, touch, force and pose data so that it can act on the physical world; no release or results are given, and sound is not mentioned.
- [Kaiwang Data (恺望数据)](https://news.pedaily.cn/202608/567244.shtml) (sells it): Touch-sensing glove recordings are one of the data types it supplies; sound, force and weight are not mentioned.
- [Shuixiang Technology (水巷科技; name transliterated)](https://news.pedaily.cn/202612/573360.shtml) (sells it): Its devices record touch and sound at the same time as video, motion-sensor and full-body movement data.
- [RhOS (星跃光影)](https://www.rhos.ai/research/aetherock/index.html) (does it in house): AetheRock is an arm-worn teaching device that collects touch and vision signals guided by force; sound is not covered.
- [GenRobot AI (简智机器人)](https://www.genrobot.ai/products/dex2) (sells it): The DAS Dex 2.0 glove records 980 touch points per hand down to about 0.1 newton, in sync with head and wrist cameras, and is sold through its sales team.
- [Ropedia](https://ropedia.com) (sells it): Its datasets list audio and motion-sensor streams next to the video, so it covers sound but the page does not offer touch or force.
- [Lumos Robotics (鹿明机器人)](https://www.lumosbot.tech/products/fastumi-pro) (sells it): The FastUMI Pro hand-held recorder can be fitted with fingertip touch sensors that record fine contact while a person handles objects.
- [Gewu Tongzhi (Chinese name not confirmed)](https://roundos.ai/funding/companies/gewu-tongzhi) (does it in house): Its robot models combine camera input with estimates of contact, force and friction, so that robots can handle materials whose behaviour changes during a task.
- [Collov Labs](https://collovlabs.com/collov-data) (sells it, partly): Partial match: recordings include wrist force and torque and gripper contact force because plain video lacks them; sound is not mentioned.
- [LiberAI (将闲科技)](https://www.liberai.com/blog/liber0) (announced only): Adding touch and force sensing to the glove recordings is listed as a future direction; sound is not mentioned.
- [Daxiao Robotics (大晓机器人, ACE Robotics)](https://www.acerobotics.com/technology/huanjingshishujucaijifangan) (sells it, partly): Partial match: its glove records three-axis touch force together with finger motion; sound is not mentioned.
- [Encord](https://encord.com/data-labs/introducing-emg-1/) (does it in house): It released an open dataset with 307 hours of field wrist muscle signals matched to first-person video, meant to reveal contact and grip that cameras miss, while noting that the signal is not a direct measure of force.
- [PsiBot (灵初智能)](https://www.psibot.ai/en/from-human-skill-to-robotic-mastery-en/) (does it in house): It records touch with its glove, trains the model to predict touch signals, and reports that this clearly improved the world model's sense of contact and collision.
- [X Square Robot (自变量机器人)](https://x2robot.com/pages/quanxtazero) (sells it): Its recording kit captures vision, touch and sound with sensors aligned to within a millisecond; the page aims this at robot training in general, not world models by name.
- [AgiBot (智元机器人)](https://www.maniformer.ai/en/dataShop) (sells it): Buyers can filter its datasets by whether touch data is included; sound is not mentioned.
- [Lightwheel AI (光轮智能)](https://lightwheel.ai/egosuite) (sells it): Its recording devices capture touch-sensor data along with depth video and body and hand pose; sound is not mentioned.
- [Acumino](https://www.acumino.ai/data) (sells it): It says the recordings it captures include live sensor readings, shown as push force from a load cell on the gripper wrist at 100 readings a second; the figures on the page are marked illustrative, and only force is shown, not sound.
- [Lute](https://www.lute.one/) (sells it): It builds touch sensors into a portable recording rig and describes its deployed model as a touch-based video-action model; this covers touch only, not sound.
- [Neura Robotics](https://neura-robotics.com/neuron-ai/) (sells it): Its robot model takes in touch, force and sound alongside 3D vision, to handle things cameras cannot tell, such as whether a lock has opened.
- [AstrAlive Intelligence](https://www.astralive.cn/data/index.html) (sells it): Its data lines up per-finger force readings, motion sensors and optionally wrist muscle signals with video, showing a case where the hand barely moves but finger force drops from 5.9 N to 0; it covers touch and force, not sound.

## LLM companies it came from
Oruk, DubGuild, Mundo AI
