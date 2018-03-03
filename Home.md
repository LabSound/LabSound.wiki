
Here's a LabSound Hello World. It plays A440 for one second.

'''c++

    int main(int, char**)
    {
        auto context = lab::MakeRealtimeAudioContext();
        
        std::shared_ptr<OscillatorNode> oscillator;
        std::shared_ptr<GainNode> gain;
        {
            ContextRenderLock r(context.get(), "Red Alert");

            oscillator = std::make_shared<OscillatorNode>(context->sampleRate());
            gain = std::make_shared<GainNode>();
            gain->gain()->setValue(0.0625f);

            // osc -> gain -> destination
            context->connect(gain, oscillator, 0, 0);
            context->connect(context->destination(), gain, 0, 0);

            oscillator->frequency()->setValue(440.f);
            oscillator->setType(OscillatorType::SINE);
            oscillator->start(0.0f); 
        };

        const int seconds = 4;
        for (int t = 0; t < seconds; ++t)
        {
            std::this_thread::sleep_for(std::chrono::seconds(1)); 
        }
        return 0;
    }
'''
